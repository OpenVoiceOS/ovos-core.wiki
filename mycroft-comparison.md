# ovos-core vs mycroft-core

This document is an attempt to provide a brief overview of the differences between ovos-core and mycroft-core, this is only a bunch of notes while proper documentation is not written

Other repositories may be linked but their functionality will not be described here

## Misc

| Feature       | Mycroft | OVOS               | Description                                             | Pull Requests                                                              |
|---------------|---------|--------------------|---------------------------------------------------------|----------------------------------------------------------------------------|
| Offline usage | :x:     | :heavy_check_mark: | Can be configured to work without internet connectivity | [#113](https://github.com/OpenVoiceOS/ovos-core/tree/dev/mycroft/listener) [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/6160306cea4510e32c0df5856d6b325573f0f0d8) [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/fd9a01ce70a04e8e7054f418de6a0fe526464b17) |
| MultiLingual | :x:     | :construction: | Can be configured to work in multiple languages at the same time | [#130](https://github.com/OpenVoiceOS/ovos-core/pull/130) [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/c967826f444e0287e8b68f387e41de5c991c5c70) [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/f00200146dabdbe9f1f7b47313546c4cfc5a2b82) [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/7e43162a7440c182adc3bbac242486644995b003) |
| HiveMind support | :warning:     | :construction: | Supports HiveMind for a distributed/remote mycroft experience | [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/c1003945b7abd5860bc9443bfa21709205c45fc2) |
| XDG compliance |:construction: |:heavy_check_mark: | All resources respect XDG standards and support multiple users |[#159](https://github.com/OpenVoiceOS/ovos-core/pull/159) [#138](https://github.com/OpenVoiceOS/ovos-core/pull/138) [#112](https://github.com/OpenVoiceOS/ovos-core/pull/112) [#104](https://github.com/OpenVoiceOS/ovos-core/pull/104) [#31](https://github.com/OpenVoiceOS/ovos-core/pull/31) [#6](https://github.com/OpenVoiceOS/ovos-core/pull/6) [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/aaa159a2d8e774ca1a6206db625487c3583078d6) |
| Usage as a lib | :x: | :heavy_check_mark: | Packaged as a library, supports derivative voice assistants | |

NOTES:
- [HiveMind](https://github.com/JarbasHiveMind) is being developed against ovos-core, development under mycroft-core is stalled, see the [hivemind wiki](https://github.com/JarbasHiveMind/HiveMind-core/wiki/Mycroft-Messages) for details
- XDG support includes multiple skill directories, all skill data, all configuration files, and all cached files
- You can build your own assistant on top of ovos-core, multiple assistants can [co-exist in the same machine and use their own configuration files](https://github.com/OpenVoiceOS/ovos-config/blob/dev/ovos_config/meta.py), ovos-core is packaged like a regular python package and can be handled as a requirement by package managers
    - examples projects: [neon-core](https://github.com/NeonGeckoCom/NeonCore/) , [hivemind-voice-sat](https://github.com/JarbasHiveMind/HiveMind-voice-sat)
## speech client


| Feature                   | Mycroft                | OVOS                | Description                                                  | Pull Requests                                             |
|---------------------------|------------------------|---------------------|--------------------------------------------------------------|-----------------------------------------------------------|
| Wake Word (listen)        | :heavy_check_mark:     | :heavy_check_mark:  | Only transcribe speech (STT) after a certain word is spoken  |                                                           |
| Wake Up Word (sleep mode) | :heavy_check_mark:     | :heavy_check_mark:  | When in sleep mode only listen for "wake up" (no STT)        | [#10](https://github.com/OpenVoiceOS/ovos-core/pull/10)   |
| Hotword (bus event)       | :x:                    | :heavy_check_mark:  | Emit bus events when a hotword is detected (no STT)        | [#2](https://github.com/OpenVoiceOS/ovos-core/pull/2)     |
| Multiple Wake Words       | :x:                    | :heavy_check_mark:  | Load multiple hotword engines/models simultaneously          | [#2](https://github.com/OpenVoiceOS/ovos-core/pull/2)     |
| Fallback STT       | :x:                    | :heavy_check_mark:  | fallback STT if the main one fails (eg, internet outage)          | [#77](https://github.com/OpenVoiceOS/ovos-core/pull/77)    
| Instant Listen            | :x:                    | :heavy_check_mark:  | Do not pause between wake word detection and recording start | [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/127dad4d06f9c764c6fc5f950dc6c30742ff1ce9)      |
| Hybrid Listen             | :x:                    | :construction:  | Do not require wake word for follow up questions             | [#150](https://github.com/OpenVoiceOS/ovos-core/pull/150) |
| Continuous Listen         | :x:                    | :construction:  | Do not require wake word, always listen using VAD            | [#150](https://github.com/OpenVoiceOS/ovos-core/pull/150) |
| Recording mode            | :x:                    | :construction:  | Save audio instead of processing speech                      | [#150](https://github.com/OpenVoiceOS/ovos-core/pull/150) |
| Wake Word Plugins         | :heavy_check_mark:     | :heavy_check_mark:  | Supports 3rd party integrations for hotword detection        |                                                           |
| STT Plugins         | :heavy_check_mark:     | :heavy_check_mark:  | Supports 3rd party integrations for STT        |                                                           |
| VAD plugins               | :x:   *                | :heavy_check_mark:  | Supports 3rd party integrations for voice activiy detection  | [#81](https://github.com/OpenVoiceOS/ovos-core/pull/81)   |

NOTES:
- [HiveMind Voice Satellite](https://github.com/JarbasHiveMind/HiveMind-voice-sat) uses ovos-core and supports the same features
- Pyaudio has a bug in python 3.10, you may need to use [this fork](https://git.skeh.site/skeh/pyaudio) (ovos-core and mk2 only)
- VAD is supported in mycroft mark2 branch, but is hardcoded for silero
- Sleep mode loop has been [rewritten in ovos-core](https://github.com/OpenVoiceOS/ovos-core/pull/10) and is much more responsive than mycroft
- [Mic handling logic](https://github.com/OpenVoiceOS/ovos-core/pull/82) has been ported from mk2 branch and is much more responsive than mycroft dev branch
- Instant / Hybrid / Continuous listen settings are experimental, good microphone and AEC are highly recommended (such as a mark2)
- in ovos-core this functionality has been [refactored and moved](https://github.com/OpenVoiceOS/ovos-core/tree/dev/mycroft/listener) to the new `mycroft.listener`module

## Audio

| Feature       | Mycroft | OVOS               | Description                                             | Pull Requests                                                              |
|---------------|---------|--------------------|---------------------------------------------------------|----------------------------------------------------------------------------|
| MPRIS integration | :x:     | :heavy_check_mark: | Integrate with MPRIS protocol | [#154](https://github.com/OpenVoiceOS/ovos-core/pull/154) |

NOTES:
- [OCP](https://github.com/OpenVoiceOS/ovos-ocp-audio-plugin) can be used with mycroft-core, but not mk2
- OCP can be controlled via MPRIS, eg. KDEConnect
- OCP can control MPRIS enabled players, eg. spotify

## Skills

| Feature       | Mycroft | OVOS               | Description                                                                  | Pull Requests |
|---------------|---------|--------------------|------------------------------------------------------------------------------|---------------|
| Skill Plugins | :x: | :heavy_check_mark: | skills can be packaged like standard python projects and installed via setup.py (eg. with pip or your package manager) | [#9](https://github.com/OpenVoiceOS/ovos-core/pull/9)              |
| User Resources | :x: | :heavy_check_mark: | Users can override resource files, eg. customize dialogs for installed skills |  [#131](https://github.com/OpenVoiceOS/ovos-core/pull/131) |
| Skill permissions | :x: | :construction: | Users can limit converse and fallback functionality per skill and configure the order in which skills are executed |  [#commit](https://github.com/OpenVoiceOS/ovos-core/commit/a169ad80132de59e1bbbee80031da5239797f567) |
| Intent Plugins | :x: | :construction: | Supports 3rd party integrations for Intent Matching |  [#100](https://github.com/OpenVoiceOS/ovos-core/pull/100) [#127](https://github.com/OpenVoiceOS/ovos-core/pull/127) [#32](https://github.com/OpenVoiceOS/ovos-core/pull/32) |

## Hardware

| Feature       | Mycroft | OVOS               | Description                                                                  | Pull Requests |
|---------------|---------|--------------------|------------------------------------------------------------------------------|---------------|
| System Plugins | :x: | :heavy_check_mark: | Support for 3rd party hardware (eg. [mk2-plugin](https://github.com/OpenVoiceOS/ovos-PHAL-plugin-mk2)) and OS level integrations (eg. [wifi-setup](https://github.com/OpenVoiceOS/ovos-PHAL-plugin-wifi-setup)) | [#46](https://github.com/OpenVoiceOS/ovos-core/pull/46)   [PHAL](https://github.com/OpenVoiceOS/ovos_PHAL)           |

NOTES:
- PHAL can be used with mycroft-core