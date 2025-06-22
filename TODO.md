# TODO

## Bug

## Immediate

- [ ] Refactoring
  - [ ] Tests
    - [ ] Set infra from bash file instead in main
- [ ] Features
  - [x] Custom Routes
  - [x] IdGenerator
  - [ ] Search by wildcard
  - [x] Load cfg directly
- [ ] Documentation
- [ ] CLI Tool template
  - [ ] new command to generate config of device
- [ ] Integrate TimescaleDB


## Refactoring

- [x] redo cli and tui with module sdk
- [ ] get rid of surrealdb
- [ ] refactor integration test so they can be runned individually
      - need to be able to configure which influx bucket and surreal database
        maybe read config config files of the individual app, else use defaults

## Ergonomics

- [ ] Tool to see data in badger

## General Improvements


## Roadmap

- [ ] Monitoring
  - [x] Metrics
  - [x] Dashboards
  - [ ] Alerts & Alarm with Grafana and Influx
  - [x] Dashboards with influx/surreal/grafana data
- [ ] Productions
  - [ ] Docker
  - [ ] Template container for device sdk
  - [ ] Kubernetes/Helm, helm in the code and pushing chart to a registry
  - [ ] Performance analysis
- [x] Event Module
  - [x] Code
  - [x] Tests
  - [x] CLI
  - [x] watch events
- [ ] DeviceSDK
  - [x] Msg store
  - [ ] Host metrics https://github.com/shirou/gopsutil
  - [ ] Buf documentation/template
  - [x] DeviceID (MAC, random, etc [save to kv store])
  - [x] Custom Routes
- [ ] ModuleSDK
  - [ ] Documentation
  - [x] Improvements
  - [x] Custom Routes
  - [x] Better reconnections
- [ ] Tui
  - [ ] Cfg
  - [ ] Cmd
  - [ ] Tlm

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
