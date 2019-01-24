List containing all command-line arguments:
* key: your device specific decryption key
* device: the interface on which the smart meter is connected to your target platform
* mqttBroker: The MQTT broker to publish the messages to
* mqttTopicRoot: Used as identical prefix for all messages published to the broker
* mqttQos: MQTT quality of service (from device to broker), see the levels [here]()
* stderrthreshold: allows to adjust the console output of glog, see [here](https://svn.apache.org/repos/asf/incubator/mesos/trunk/third_party/glog-0.3.1/doc/glog.html?p=1197837) for more details

Argument type and default value:
* [key](https://github.com/NEXXTLAB/go-smarty-reader/blob/e9da7eceaa3cdea844bb29ddcb2721910005f258/cmd/util/CommonFlagParsing.go#L43): String, ""
* [device](https://github.com/NEXXTLAB/go-smarty-reader/blob/e9da7eceaa3cdea844bb29ddcb2721910005f258/cmd/util/CommonFlagParsing.go#L44): String, ""
* [mqttBroker](https://github.com/NEXXTLAB/go-smarty-reader/blob/e9da7eceaa3cdea844bb29ddcb2721910005f258/cmd/util/CommonFlagParsing.go#L46): String, "ssl://iot.eclipse.org:8883"
* [mqttTopicRoot](https://github.com/NEXXTLAB/go-smarty-reader/blob/e9da7eceaa3cdea844bb29ddcb2721910005f258/cmd/util/CommonFlagParsing.go#L48): String, "nexxtlab/dev/smarty/go/"
* [mqttQos](https://github.com/NEXXTLAB/go-smarty-reader/blob/e9da7eceaa3cdea844bb29ddcb2721910005f258/cmd/util/CommonFlagParsing.go#L50): Integer, 2
