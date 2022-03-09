Software development requires different levels of testing at each individual level fo the development lifecycle. Thought the scope of the testing is different, it **shall always be automated where possible**.

## Rules

1. All software is tested
2. All tests are automated 
3. Only 'released' code can go to the Test environment
4. Only tested releases in the **Test** environment can go to Production

## Unity Development Environments

| Environment | Owner | Description | Gate | Tenant Accessible |
| ----------- | ----- | ----------- | ---- | ----------------- |
| Development | Dev Teams | Environment for the initial and continued development of a unity software component  | Unit test | No |
| Software Integration and Test (SIT) | Dev team leads | Environment for the integration between components of the Unity system (across service areas) | Unit Test |
| Test |  PSE/I&T |  Environment for mature components and formal testing of the entire system before release to production | Integration tests | No |
| Production | PSE | Production environment for the Unity platform | System Release Testing | Yes |

