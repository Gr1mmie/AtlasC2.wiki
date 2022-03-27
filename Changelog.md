Atlas Changelog

## v1.2.0 - Hephasus
<details>
<summary>Must</summary>

- [ ] Customize Sleep & Implement Jitter
  - [x] Implement Jitter
  - [ ] Create API endpoint to modify Sleep/Jitter params on the fly

- [ ] Allow for operator to compile implant
  - [ ] Implement feature to compile implant
  - [ ] Create API endpoint to compile implant 

- [ ] Allow for execution of multi-word commands via cmd.exe

- [ ] Allow for passing of multiple params to ExecuteAssemMethod task

- [ ] Extend Atlas Admin utils "suite"
  - [ ] `cp`
  - [ ] `cat`

- [ ] Centralize API Models 

</details>

<details open>
<summary>Wants</summary>

- [ ] Extend compiling component to generate VBA/JScript/PS/CSharp/cmd.exe droppers/loaders/stagers from templates -> most likely a Hermes(v1.3) feature 

- [ ] AppDomain manipulation tasks -> most likely a Hermes(v1.3) feature
  - [ ] Create AppDomain
  - [ ] Remove AppDomain
  - [ ] View Created AppDomains
  - [ ] Add option to Load that allows for selection of AppDomain to load to

- [ ] Extend Atlas Admin utils to allow for basic infil/exfil
  - [ ] `upload`
  - [ ] `download`

</details>

## Hotfixes
v1.0.1 (3/25/22) - Added sleep into while loop waiting for incoming tasks and set process to `Idle` on startup