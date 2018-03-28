EMANE scenarios consist of a mix of applications running in
collaboration, each with its own configuration.  Even for a modest
network of ten to twenty nodes, the number of scenario files grows
quickly, becoming unwieldy to maintain.

Fortunately, there tends to be a lot of configuration duplication
between scenarios, between the nodes within a scenario or even between
the slight variations of the same scenario targetted for different
test beds. ETCE provides two mechanisms - *template files* and *base
directories* - that help to exploit this redundancy and reduce the
effort of writing and maintaining tests.

The notion of a template file is clear enough. Distill the variations
of a given configuration file across all of its instances into a
single file where textual differences are replaced with a template
variable. Feed the variable values into an automated process that
generates the family of files from the template.

This `platform.xml` from EMANE Tutorial [Demonstration
4](https://github.com/adjacentlink/emane-tutorial/wiki/Demonstration-4)
serves as a good example. This file is written for a very specific
case - for an EMANE instance containing NEM 1, with a Virtual
Transport address of 10.100.0.1, with flow control turned off and PHY
layer frequency of 2.0 GHz. The instance expects its host to have a
network device named `eth1` and with the EMANE DTDs installed in the
usual location.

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

  <nem id="1" definition="ieee80211abgnem.xml">
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.1"/>
      <param name="mask" value="255.255.255.0"/>
      <param name="flowcontrolenable" value="off"/>
    </transport>
    <mac definition="ieee80211abgmac.xml">
      <param name="flowcontrolenable" value="off"/>
    </mac>
    <phy>
      <param name="frequencyofinterest" value="2G"/>
      <param name="frequency" value="2G"/>
    </phy>
  </nem>
</platform>
```

Here is the same file rewritten with several text snippets replaced by
template variables. ETCE uses the Mako library for templating so
variables are written using the [Mako
Syntax](http://docs.makotemplates.org/en/latest/syntax.html).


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

  <nem id="${etce_index}" definition="ieee80211abgnem.xml">
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.${etce_index}"/>
      <param name="mask" value="255.255.255.0"/>
      <param name="flowcontrolenable" value="${flowcontrolenable}"/>
    </transport>
    <mac definition="ieee80211abgmac.xml">
      <param name="flowcontrolenable" value="${flowcontrolenable}"/>
    </mac>
    <phy>
      <param name="frequencyofinterest" value="${frequency}"/>
      <param name="frequency" value="${frequency}"/>
    </phy>
  </nem>
</platform>
```

It's worth noting that the variables chosen for replacement in this
example tend to vary over different underlying sources. `dtdpath` is a
placeholder for the root of a URI pointing to the XML DTDs needed to
validate the file.  This is unlikely to be the same value on different
test beds and, for developers, may even change on the same machine
when running different application versions or test builds.  Likewise,
the network devices named by `emane_ota_device` and
`emane_eventservice_device` will certainly differ on a host by host
basis.  `flowcontrolenable` and `frequency` values are settings that
may differ across scenarios or between different nodes in a
scenario. And, finally, `etce_index` differentiates the collection of
nodes in one scenario.

One working goal of ETCE is to eliminate hand-jamming configuration
changes. 

| Variable                                   | Variation                                   |
|--------------------------------------------|---------------------------------------------|
| dtdpath                                    | test bed, application version               |
| emane_ota_device, emane_evenservice_device | test bed, host                              |
| flowcontrolenable, frequency               | scenario, nodes in a scenario               |
| etce_index                                 | nodes in a scenario                         |


```
#> tree rfpipe/basic
rfpipe/basic
|__ doc
|__ helper
|   |__ emanephyinit.eel
|__ node.tpl
|   |__ mgen.script
|   |__ otestpointd.xml
|   |__ otestpoint-recorder.xml
|   |__ platform.xml
|   |__ probe-emane-physicallayer.xml
|   |__ probe-emane-rfpipe.xml
|   |__ probe-emane-virtualtransport.xml
|   |__ rfpipemac.xml
|   |__ rfpipenem.xml
|   |__ rfpipepcr.xml
|   |__ transvirtual.xml
|__ steps.xml
|__ test.xml
```