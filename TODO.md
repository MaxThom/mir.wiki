# TODO

## Bug

- [ ] Core reload devices if db d/c

## Immediate

- [ ] Refactoring
  - [x] Tests
    - [x] Set infra from bash file instead in main
  - [x] Upgrade Surreal to v2
- [ ] Features
  - [x] Custom Routes
  - [x] IdGenerator
  - [ ] Search by wildcard
  - [x] Load cfg directly
- [ ] Documentation
- [ ] CLI Tool template
  - [ ] new command to generate config of device

## Refactoring

## Ergonomics

- [ ] Tool to see data in badger

## General Improvements


## Roadmap

- [ ] Monitoring
  - [x] Metrics
  - [x] Dashboards
  - [ ] Alerts & Alarm with Grafana and Influx
  - [x] Dashboards with influx/surreal/grafana data
- [x] Productions
  - [x] Docker
  - [x] Template container for device sdk
  - [x] Kubernetes/Helm, helm in the code and pushing chart to a registry
  - [x] Performance analysis
- [x] Event Module
  - [x] Code
  - [x] Tests
  - [x] CLI
  - [x] watch events
- [ ] DeviceSDK
  - [x] Msg store
  - [ ] Host metrics https://github.com/shirou/gopsutil
  - [x] Buf documentation/template
  - [x] DeviceID (MAC, random, etc [save to kv store])
  - [x] Custom Routes
- [x] ModuleSDK
  - [x] Documentation
  - [x] Improvements
  - [x] Custom Routes
  - [x] Better reconnections
- [x] Tui
  - [x] Cfg
  - [x] Cmd
  - [x] Tlm

## Future

- [ ] DeviceSDK
  - [ ] Bbolt integration (choose between that and badger)
  - [ ] Tool to see data in badger
  - [ ] Disk size limits as well as TTL
- [ ] ModuleSDK
  - [ ] Handle protocache registry and can use device schema
  - [ ] Should the schema be in the nats kv?
- [ ] Scope in namespace
- [ ] Service in trigger chain
- [ ] Autotwin template
