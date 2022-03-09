Software development requires different levels of testing at each individual level fo the development lifecycle. Thought the scope of the testing is different, it **shall always be automated where possible**.

## Unity Development Environments

| Environment | Description | Gate | Tenant Accessible |
| ----------- | ----------- | ---- | ----------------- |
| Development | Environment for the initial and continued development of a unity software component  | Unit test | No |
| Software Integration and Test (SIT) | Environment for the integration between components of the Unity system (across service areas) | Unit Test |
| Test | Environment for mature components and formal testing of the entire system. | Integration tests | No |
| Production | Production environment for the Unity platform | System Release Testing | Yes |

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```