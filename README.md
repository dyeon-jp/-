# Model 2 Diagram

```mermaid
flowchart LR
    A[ICTEFFIC (디지털 자기효능감)] --> M[ICTINFO (정보 활용 관행)]
    B[IC173Q01JA (국어 수업 내 ICT 활용)] --> M
    M --> Y[PVREAD (읽기 소양)]

    C[ESCS] -.-> M
    C -.-> Y
    D[성별] -.-> M
    D -.-> Y

