![Map Visual](https://files.oaiusercontent.com/file-P89pUXnqDxueogMaVZbdNv?se=2025-01-03T07%3A37%3A14Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D604800%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3Db5299617-3aae-4ccc-adfd-47c915d43fec.webp&sig=Z9CmT7WquGpjbm1zcRxwvLTiLlqNMV8KddyR9vI1FBM%3D)

# Apache Management Script Workflow

This page outlines the workflow and structure of the Apache Management script.

## **Flowchart Representation**

```mermaid
graph TD
    A[Main Menu] --> B[Start Apache]
    A --> C[Status Apache]
    A --> D[Restart Apache]
    A --> E[File Management]
    A --> F[Stop Apache]
    A --> G[Exit Script]

    B --> B1[Execute 'sudo service apache2 start']
    B1 --> B2{Check Success?}
    B2 --> B3[Display Success Message]:::success
    B2 --> B4[Display Error Message]:::error

    C --> C1[Execute 'sudo service apache2 status']
    C1 --> C2[Wait for Input to Return]

    D --> D1[Execute 'sudo service apache2 restart']
    D1 --> D2{Check Success?}
    D2 --> D3[Display Success Message]:::success
    D2 --> D4[Display Error Message]:::error

    E --> E1[File Management Menu]
    E1 --> E2[Rename File]
    E1 --> E3[Copy File]
    E1 --> E4[Move File]
    E1 --> E5[Back to Main Menu]

    E2 --> E21[Prompt for File Path & New Name]
    E21 --> E22[Rename using 'mv']
    E22 --> E23[Display Success or Error Message]

    E3 --> E31[Prompt for File Path & Destination]
    E31 --> E32[Copy using 'cp']
    E32 --> E33[Display Success or Error Message]

    E4 --> E41[Prompt for File Path & Destination]
    E41 --> E42[Move using 'mv']
    E42 --> E43[Display Success or Error Message]

    F --> F1[Execute 'sudo service apache2 stop']
    F1 --> F2{Check Success?}
    F2 --> F3[Display Success Message]:::success
    F2 --> F4[Display Error Message]:::error

    G --> G1[Clear Screen]
    G1 --> G2[Exit Script]

    classDef success fill:#bbf,stroke:#0f0,stroke-width:2px;
    classDef error fill:#fbb,stroke:#f00,stroke-width:2px;


