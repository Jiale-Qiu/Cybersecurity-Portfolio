# 01 - Creating a Threat Model

## Mapping Assets and Components

To audit this harness, I'll first create a threat model of the harness. A threat model will help me paint a clearer picture of what I actually need to protect (assets) and how an attacker can actually affect those assets.

According to Microsoft's *[Engineering Fundamentals Playbook](https://microsoft.github.io/code-with-engineering-playbook/security/threat-modelling/)*, I'll start with a diagram and include data flows.

At the very center of an AI agent, is well, the AI itself—the LLM. After running the forensics VM and other software, my computer will not have enough performance to run a locally hosted LLM. Therefore, I opted to use NVIDIA's NIM API running Mistral 4 Large. This however, would introduce a new trust boundary as data would be recieved by an external third party. Drawn on the diagram includes the system prompt and extra context the analyst provides.

This LLM processes files inside the provided DFIR evidence pool, which its path is provided on startup. On startup, the harness locates critical forensic artifacts such as Event Logs and Registry Hives, and runs automatic parsing tools such as EvtxECmd or RECmd (The analyst can specify if they want to skip an artifact type). The parser output is then saved as files on disk, which in turn get mounted into a DuckDB database. The DFIR evidence pool is attacker controlled, which in turn means that the parsed artifact output is also attacker-controlled. Thus, a trust boundary for attacker-controlled data can be formed around the two.

The DuckDB database and DFIR evidence pool is primarily accessed by the LLM through tools. Instead of listing each individual tool out and cluttering the view, I grouped them into two seperate categories: Read-Only and Read/Write/Execute.

The read-only tools serve one main purpose, which is to view evidence. Although not individually named in the diagram, it is best to explain the tools involved.
- query_duckdb: SQL Query for the DuckDB database. Requires human approval unless disabled in settings. However, a well-crafted query can still read OS files—this path should be removed.`
- read_file: Reads the evidence pool and parsed artifact output. Although not drawn in diagram, it can also read other files such as the findings file, priority file, and scratch files. This tool also requires human approval.`
- list_directory: Can list directories of the evidence pool to get a general idea of the file structure. Lists the same files as `read_file`, but does not require human approval.`
- open_timeline_explorer: The LLM can open the Eric Zimmerman's Timeline Explorer GUI. Needs analyst approval.
- calculate, decode_base64, decode_hex, xor_decode: Maths tools. No read, write, or execute associated.

On the other hand contains the Read/Write tools and Code Execution tools. They are also not individually named, but each serves a different purpose.
- run_terminal: The LLM can request to execute any terminal command. This tool requires analyst approval.
- write_scratch_file: The LLM requests to create a file inside the provided scratch folder. This tool requires analyst approval
- register_table: The LLM adds a new view to the DuckDB database, but cannot delete or overwrite. Does not require analyst approval.
- record_finding: The LLM records a new finding and saves it to the findings file. Does not require analyst approval
- mark_important: The LLM tags a file as important to the case. This tag is saved to the LLM Priority File. Does not require analyst approval.

As drawn in the diagram, the LLM Findings and Priority files are injected into the system prompt and can persist between sessions.

![DFIR Harness Threat Model](Images/01/threat-model.png)
[*Click Image to Expand*](Images/01/threat-model.png)

*Notes to elaborate on later: approval fatigue (t9); learned about the importance of shift-left security; learned how to make a threat model*

## Mapping Assets and Components

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |