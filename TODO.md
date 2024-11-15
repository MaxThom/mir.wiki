# TODO

## Bug

- [ ] add to tooltip for newly created device
- [ ] search bug

## Immediate

- [ ] redo sdk
- [ ] test for device sdk with commands
- [ ] test for module sdk on new events/request
- [ ] errors in CLI
- [x] serve cli
- [x] swarm
- [ ] readme


## Refactoring

- [ ] redo module sdk
      - add request headers and original request
      - error of request also to be unwrap in sdk
      - for server request listen, return error or the exact type
- [ ] redo cli and tui with module sdk
- [ ] get rid of surrealdb
- [ ] surreal update api, maybe try to remove optional
      optional becomes deletable fields with NONE
      non-optional presence is tested with empty/default struct/value
- [ ] refactor integration test so they can be runned individually
      - need to be able to configure which influx bucket and surreal database
        maybe read config config files of the individual app, else use defaults

## Core

- [ ] device update patch

## Protoflux

- [ ] prometheus metrics (jitter, tlm_count, schema_req, schema_err, etc)
- [ ] work on protodash
- [ ] tui for telemetry
- [ ] schema force update or version or something

## Protocmd

- [ ] Prometheus metrics
- [ ] tui

## Ergonomics

## General Improvements

- [ ] add a self identifier for each mir sdk user which is the app-name +  generated guid.
      each request from the sdk should have this identifier. Subsequent request such as events
      should have this id. With this, a service can subcribe to a device update event as well
      as publishing device update events. This will prevent a loop of request/events.
- [ ] add a new token to msg subjects for namespace of instances of mir
