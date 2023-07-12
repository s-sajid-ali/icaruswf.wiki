Overview of ICARUS-workflow with HEPnOS.

```mermaid
graph TD;
    create-server-->connection-file;
    connection-file-->create-queue;
    create-queue-->loadA;
    create-queue-->loadB;
    create-queue-->loadC;
    create-queue-->loadD;
    loadA-->process;
    loadB-->process;
    loadC-->process;
    loadD-->process;
    process-->shutdown;
```