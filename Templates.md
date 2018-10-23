EMANE scenarios consist of a mix of applications running in
collaboration, each with its own configuration.  Even for a modest
network of ten to twenty nodes, the number of scenario files grows
quickly, becoming unwieldy to maintain.

Fortunately, there tends to be a lot of configuration duplication
between scenarios, between the nodes within a scenario or even between
the slight variations of the same scenario targetted for different
test beds. ETCE provides two mechanisms - *template files* and *base
directories* - that exploit this redundancy and reduce the effort of
writing and maintaining tests.

The notion of a template file is clear enough. Take a configuration
file that occurs in many minor variations and rewrite it in a generic
form where the textual differences are replaced by template variables
that can be filled out in an automated process.

This EMANE `platform.xml` file serves as a good example. This file is
written for a very specific case - for an EMANE instance containing
NEM 1, with a Virtual Transport address of 10.100.0.1, with flow
control turned off and PHY layer frequency of 2.0 GHz. The instance
expects its host to have a network device named `eth1` and with the
EMANE DTDs installed in the usual location.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE platform SYSTEM "file:///usr/share/emane/dtd/platform.dtd">
<platform>
  <param name="otamanagerchannelenable" value="on"/>
  <param name="otamanagerdevice" value="eth1"/>
  <param name="otamanagergroup" value="224.1.2.8:45702"/>
  <param name="eventservicegroup" value="224.1.2.8:45703"/>
  <param name="eventservicedevice" value="eth1"/>
  <param name="controlportendpoint" value="0.0.0.0:47000"/>

  <nem id="1" definition="rfpipenem.xml">
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.1"/>
      <param name="mask" value="255.255.255.0"/>
      <param name="flowcontrolenable" value="off"/>
    </transport>
    <mac definition="rfpipemac.xml">
      <param name="flowcontrolenable" value="off"/>
    </mac>
    <phy>
      <param name="frequencyofinterest" value="2G"/>
      <param name="frequency" value="2G"/>
    </phy>
  </nem>
</platform>
```

Here is the same file rewritten as a template file.  ETCE uses the
Mako library for templating so variables are written using the
[Mako Syntax](http://docs.makotemplates.org/en/latest/syntax.html).


```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE platform SYSTEM "${dtdpath}/usr/share/emane/dtd/platform.dtd">
<platform>
  <param name="otamanagerchannelenable" value="on"/>
  <param name="otamanagerdevice" value="${emane_ota_device}"/>
  <param name="otamanagergroup" value="224.1.2.8:45702"/>
  <param name="eventservicegroup" value="224.1.2.8:45703"/>
  <param name="eventservicedevice" value="${emane_eventservice_device}"/>
  <param name="controlportendpoint" value="0.0.0.0:47000"/>

  <nem id="${etce_index}" definition="rfpipenem.xml">
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.${etce_index}"/>
      <param name="mask" value="255.255.255.0"/>
      <param name="flowcontrolenable" value="${flowcontrolenable}"/>
    </transport>
    <mac definition="rfpipemac.xml">
      <param name="flowcontrolenable" value="${flowcontrolenable}"/>
    </mac>
    <phy>
      <param name="frequencyofinterest" value="${frequency}"/>
      <param name="frequency" value="${frequency}"/>
    </phy>
  </nem>
</platform>
```

It's worth noting that template variable values vary over different
underlying sources. In this example, `dtdpath` is a placeholder for
the root of the URI pointing to the XML DTDs needed to validate the
file.  It's value tends to be fixed across tests, but may vary by
testbed or by directory location for multiple versions of the same
tools installed alongside each other.  The network device variables
`emane_ota_device` and `emane_eventservice_device` frequently differ
across testbeds. `flowcontrolenable` and `frequency` are likely differ
between scenarios and nodes in a scenario. `etce_index` is a reserved
ETCE template variable that helps differentiate nodes in a
scenario. It is often used directly or in a simple arithmetic
expression to create distinct number values for each node - EMANE
NEM IDs, IP addresses, etc.

ETCE accepts template variable values from three different sources to
support these different levels of variation:

1. From `overlay` and `overlaylist` elements in the Test Directory `test.xml` file.
2. In the `[overlay]` section of the [etce.conf](etce.conf) file.
3. From an environment varialble as permitted by the [etce.conf](etce.conf) `ENV_OVERLAYS_ALLOW`
   configuration parameter.


| Variable                                       | Variation                       | Location             |
|------------------------------------------------|---------------------------------|----------------------|
| `emane_ota_device`, `emane_evenservice_device` | test bed, host                  | etce.conf overlays   |
| `dtdpath`                                      | test bed, application version   | environment eariable |
| `flowcontrolenable`, `frequency`               | scenario, nodes in a scenario   | `test.xml`           |
| `etce_index`                                   | nodes in a scenario             | `test.xml`           |

ETCE Test Directories that include template variables are said to be
*unpublished*; the directory's files cannot be used by applications
until the template values are filled in. To *publish* a Test Directory
means to convert it to a format where all files are generated
from its templates with values filled in.

Converting our previous example Test Directory to use templates
may results in a new `test.xml` file such as this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<test>
  <name>rfpipe.basic</name>

  <description>
    A 4-node all-informed test run with default configuration. Each
    node sends two 512 byte packets/second for 60 seconds. Tests basic
    functionality.
  </description>

  <overlays>
    <!-- Enable flow control for all nodes -->
    <overlay name="flowcontrolenable" value="on"/>
  </overlays>

  <templates indices="1-4">
    <directory name="rfpipe">
      <!-- Nodes 1 and 2 operate at 2.0GHz, 3 and 4 at 2.3GHz -->
      <overlays>
        <overlaylist name="frequency" values="2.0G,2.0G,2.3G,2.3G"/>
      </overlays>
    </directory>
  </templates>
</test>
```

The new file adds an `overlays` and `templates` section where test
specific template values are defined.

The overlays section is used to set template values when the variable
takes one fixed value in the test. In our example, the text `on` will
be substituted for all occurrences of the `${flowcontrolenable}`
template variable in the Test Directory files.

The reserved `etce_index` variable is added to the set of available
template variables when the `templates` section of `test.xml` is
defined. The `templates` element requires an `indices` attribute that
enumerates the values that `etce_index` takes. The `indices` value
uses a hyphen to define index ranges and a colon to concatenate
discontinous ranges. For example, `1-3:7:10-13` means `etce_index`
will take values 1,2,3,7,10,11,12 and 13.

Any number of `directory` sub-elements may appear within the
`templates` element. The `directory` `name` attribute indicates that
the Test Directory contains a sub-directory called `rfpipe.tpl` that
will be replicated for each value of `etce_index` when the test is
published (the ".tpl" suffix is set by the [etce.conf](etce.conf)
TEMPLATE_DIRECTORY_SUFFIX configuration variable). For each value
of `etce_index`, a subdirectory 

