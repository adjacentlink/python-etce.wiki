ETCE organizes EMANE scenarios into *ETCE Test Directories*. An ETCE Test Directory:

* Requires a `test.xml` file with a name and description of the scenario.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<test>
  <name>rfpipe.basic</name>

  <description>
    A 4-node all-informed test run with default configuration. Each
    node sends two 512 byte packets/second for 60 seconds. Tests basic
    functionality.
  </description>
</test>
```


* Requires a `steps.xml` file that organizes the test's sequence
  of Wrapper invocations into a sequence of user defined steps.


```xml
<?xml version="1.0" encoding="UTF-8"?>
<steps>
  <using package="emane"/>
  <using package="otestpoint"/>
  <using package="utils"/>
  <step name="emane.start">
    <run wrapper="emane"/>
    <run wrapper="top"/>
  </step>
  <step name="initialcondition">
    <run wrapper="emanephyinit">
      <arg name="eventservicedevice" value="${emane_eventservice_device}"/>
    </run>
    <run wrapper="emanecommand"/>
  </step>
  <step name="otestpoint.start">
    <run wrapper="otestpointrecorder"/>
    <run wrapper="otestpointd"/>
  </step>
  <step name="run">
    <run wrapper="emaneeventservice"/>
    <run wrapper="mgen"/>
  </step>
  <step name="otestpoint.stop">
    <stop wrapper="otestpointrecorder"/>
    <stop wrapper="otestpointd"/>
  </step>
  <step name="emanesh.snapshot">
    <run wrapper="emaneshsnapshot"/>
  </step>
  <step name="emane.stop">
    <stop wrapper="top"/>
    <stop wrapper="emane"/>
    <stop wrapper="emaneeventservice"/>
  </step>
</steps>
```


* Organizes scenario configuration files into subdirectories named
  for the host on which they run.


```
$> tree -d rfpipe.basic.published
rfpipe.basic.published
|__ helper
|   |__ emanephyinit.eel
|__ node-001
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
|__ node-002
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
|__ node-003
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
|__ node-004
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

Use the `etce-test list` command to query Test Directory details. `etce-test` walks
the provided path to discover all Test Directories contained in the directory tree. 

```
$> etce-test list emane-tests/regression/internal/rfpipe
rfpipe.basic
rfpipe.flowcontrol
rfpipe.latency
rfpipe.mesh_sa_voice_video.10mbps
rfpipe.mesh_sa_voice_video.1mbps
rfpipe.mobility_rssi
rfpipe.p2p_uni
rfpipe.runtimeconfig

$> etce-test list -v emane-tests/regression/internal/rfpipe/basic
------------
rfpipe.basic
------------
location:
  emane-tests/regression/internal/rfpipe/basic
description:

    A 4-node all-informed test run with default configuration. Each node sends
    two 512 byte packets/second for 60 seconds. Tests
    basic functionality.

overlays:
        dtdpath
        emane_eventservice_device
        emane_ota_device
        etce_hostname
        etce_index
        etce_log_path
        subid
        tun_device
```
