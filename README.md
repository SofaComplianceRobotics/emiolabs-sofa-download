# Action sofarobotics-download

GitHub actions to download and unzip SOFA Robotics.

Specificities:
- Bundled Python
- Compliance Robotics GUI

## Action Usage 

- This action download SOFA Robotics binaries from SofaComplianceRobotics/SofaRobotics.CI and unzip
- By default, these binaries contain:
  - *SOFA* from master branch,
  - *SoftRobots*,
  - *SoftRobots.Inverse*,
  - *STLIB*,
  - *SofaPython3*,
  - *BeamAdapter*,
  - *Cosserat*, and
  - Compliance Robotics *SofaGLFW/robotics* plugins
  
### Inputs

```yaml
- uses: SofaComplianceRobotics/sofarobotics-download@main
  with:
    
```
