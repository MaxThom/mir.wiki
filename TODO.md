# TODO

## Bug

## Immediate

- [ ] Refactoring
  - [x] change apiVersion/Name to
        apiVersion: mir/v1alpha
        kind: [event|device]
  - [ ] combine api
  - [ ] hide api
  - [x] mir_models to become mir_v1
  - [ ] put transform close to api
  - [ ] event/device/object type to private
  - [ ] core update device reported props
  - [ ] Tests
    - [ ] Remove all sleep for sync channels
    - [ ] Set infra from bash file instead in main

## Refactoring

- [ ] redo cli and tui with module sdk
- [ ] get rid of surrealdb
- [ ] surreal update api, maybe try to remove optional
      optional becomes deletable fields with NONE
      non-optional presence is tested with empty/default struct/value
- [ ] refactor integration test so they can be runned individually
      - need to be able to configure which influx bucket and surreal database
        maybe read config config files of the individual app, else use defaults

## Ergonomics

- [ ] Tool to see data in badger

## General Improvements

- [ ] cli edit config and/or write default if not there
- [ ] cli log to see log of cli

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
  - [ ] DeviceID (MAC, random, etc [save to kv store])
  - [ ] Custom Routes
- [ ] ModuleSDK
  - [ ] Documentation
  - [ ] Improvements
  - [ ] Custom Routes
  - [ ] Better reconnections
- [ ] Tui
  - [ ] Cfg
  - [ ] Cmd
  - [ ] Tlm

## Future

- [ ] DeviceSDK
  - [ ] Bbolt integration (choose between that and badger)
  - [ ] Tool to see data in badger
  - [ ] Disk size limits as well as TTL
- [ ] Scope in namespace
- [ ] Service in trigger chain
- [ ] Autotwin template
