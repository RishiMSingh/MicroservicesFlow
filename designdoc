flowchart TD
    W["Wiki repository"] --> IW["Wiki chunking and embedding"]
    C["Code repositories"] --> IC["Code chunking and embedding"]
    IW --> VD[("Vector database")]
    IC --> VD

    F["Selected business flow"] --> Q["Create retrieval query"]
    Q --> VD
    VD --> R["Retrieve relevant chunks"]
    R --> CS["Rank candidate services"]
    CS --> DV["Verify code dependencies"]
    DV --> PW["Proposed workflow"]
    PW --> HR["Human review"]
    HR --> UI["Approved visualization"]
