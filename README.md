### Hi, I'm Evan Gao

I work on Linux networking, JVM tooling, and infrastructure for AI coding agents.

#### Upstream contributions

- **Linux kernel** · Fixed [two lock cycles reported by syzbot](https://github.com/torvalds/linux/commit/eb1715772e7bacf02319e925d324b78659fd1f19) between LAPB and lapbeth and bounded the receive queue. [All three mainline patches](https://github.com/torvalds/linux/commit/6dbe9d501cfa45a8a3e49cc3001f279e671d10f8)
- **Netty** · [Added per-header control over HPACK indexing](https://github.com/netty/netty/pull/18501) so one-off values like request IDs can stay out of the HTTP/2 dynamic table.
- **syzkaller** · [Added Open vSwitch action descriptions](https://github.com/google/syzkaller/pull/8347) so the fuzzer can generate structured `OVS_PACKET_CMD_EXECUTE` requests.

#### Projects

- [FPSMaster](https://github.com/FPSMasterTeam/FPSMaster-Edge) · I started this Minecraft client and work on rendering, memory usage, and the [launcher](https://github.com/FPSMasterTeam/FPSMaster-Launcher).
- [c2j-native-deobfuscator](https://github.com/gaoyu06/c2j-native-deobfuscator) · A JVM tool that reconstructs Java bytecode from JNI calls.
- [JuCode](https://github.com/JuCode-Team/JuCode) · I co-built a self-hosted LLM gateway that routes requests across providers and handles failover for coding agents.

[gaoyu.dev](https://gaoyu.dev)
