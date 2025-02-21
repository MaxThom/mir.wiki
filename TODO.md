# TODO

## Bug

## Immediate

- [ ] audit module
  - [ ] capture all events
  - [ ] write to store
  - [ ] link to device
  - [ ] cli

## Refactoring

- [ ] redo cli and tui with module sdk
- [ ] get rid of surrealdb
- [ ] surreal update api, maybe try to remove optional
      optional becomes deletable fields with NONE
      non-optional presence is tested with empty/default struct/value
- [ ] refactor integration test so they can be runned individually
      - need to be able to configure which influx bucket and surreal database
        maybe read config config files of the individual app, else use defaults

## Event Store

- [ ] add a new event object in surreal
- [ ] liscen to all events and write to event store
- [ ] new event object part of an event with msg, desc, related object
      Event: {id: uuidv7, title: "device online", message: "device 'xx' has came online", related: {api:"device", apiVersion:"v1alpha", name:"xx", namespace:"default"}}
- [ ] Payload is the related object
- [ ] The event could be in a header, cbor, protobuf, or json

## Ergonomics

## General Improvements

- [ ] cli edit config and/or write default if not there
- [ ] cli log to see log of cli

## Roadmap

- [ ] Monitoring
  - [x] Metrics
  - [ ] Dashboards
  - [ ] Alerts & Alarm with Grafana and Influx
  - [ ] Dashboards with influx/surreal data
- [ ] Productions
  - [ ] Docker
  - [ ] Template container for device sdk
  - [ ] Kubernetes/Helm
  - [ ] Performance analysis
- [ ] Event Module
  - [ ] Code
  - [ ] Tests
  - [ ] CLI
  - [ ] watch events
- [ ] DeviceSDK
  - [ ] Msg store
  - [ ] Host metrics https://github.com/shirou/gopsutil
  - [ ] Buf documentation/template
  - [ ] DeviceID (MAC, random, etc [save to kv store])
  - [ ] Custom Routes
- [ ] ModuleSDK
  - [ ] Documentation
  - [ ] Improvements
  - [ ] Custom Routes
- [ ] Tui
  - [ ] Cfg
  - [ ] Cmd
  - [ ] Tlm
