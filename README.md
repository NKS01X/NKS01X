<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NKS01X/NKS01X/c5a217810bf349ad88461accf62376dabaedc785/assets/port-dusk.svg">
  <img src="https://raw.githubusercontent.com/NKS01X/NKS01X/c5a217810bf349ad88461accf62376dabaedc785/assets/port-day.svg" width="100%" alt="Nikhil Kumar Singh, Full-Stack AI Engineer. A cat watches the NKS01X ship as a crane moves a container over the harbor.">
</picture>

<p align="center">
  <a href="https://www.iamnikhil.dev/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/NKS01X">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/NKS01X?tab=repositories">Repositories</a>
</p>

I’m **Nikhil**, a **Full-Stack AI Engineer**. I build distributed systems and developer tools in **Go** and **Rust**. I wrote [Vortex](https://github.com/NKS01X/Vortex) to manage containers, [vortex-proxy](https://github.com/NKS01X/vortex-proxy) to route traffic, and [Kind DB](https://github.com/NKS01X/Kind-DB) to keep the two in sync.

### From one container to three

Here’s how Vortex responds when an app jumps from **100 to 300 requests per second**.

<p align="center">
  <a href="https://github.com/NKS01X/vortex-proxy"><img width="33%" src="./assets/proxy.svg" alt="vortex-proxy measures 300 requests per second"></a><a href="https://github.com/NKS01X/Kind-DB"><img width="33%" src="./assets/db.svg" alt="Kind DB streams the change over gRPC Watch"></a><a href="https://github.com/NKS01X/Vortex"><img width="33%" src="./assets/vortex.svg" alt="Vortex scales from one replica to three"></a>
</p>

<details>
<summary><b>Trace it in the code</b></summary>

1. Every second, the [Rust proxy](https://github.com/NKS01X/vortex-proxy/blob/46229a02dc9cb6e23306c62130788cf44635d7ff/src/main.rs#L164-L203) reads and resets the request counter, then writes the rate to Kind DB.
2. [Kind DB](https://github.com/NKS01X/Kind-DB/blob/8063d625b470ca7e8732cf2eec83ea2ecf60c5fb/src/server.rs#L664-L686) sends the update to the Vortex daemon, which watches the `vortex:metrics:` prefix.
3. The [Go daemon](https://github.com/NKS01X/Vortex/blob/4ed12013c5291e4c8ea04306bc82e8db3658ecc5/daemon/daemon.go#L95-L154) calculates `300 / 100 = 3` and queues a scaling job.
4. The [control plane](https://github.com/NKS01X/Vortex/blob/4ed12013c5291e4c8ea04306bc82e8db3658ecc5/vortex-control-plane/vman/manager.go#L102-L140) sees one container running and starts two more.

</details>

### Languages and build tools

- **[Nikium](https://github.com/NKS01X/Nikium)** is my programming language. [Try it in the browser](https://www.nikium-playground.iamnikhil.dev/) or [read the interpreter](https://github.com/NKS01X/Nikium/tree/main/evaluator).
- **[Vitis](https://github.com/NKS01X/Vitis)** uses indentation to spot independent build steps. [See how it builds Rust and Go in parallel](https://github.com/NKS01X/Vitis/blob/master/examples/rust-go/Vitisfile).

Find me on [Codeforces](https://codeforces.com/profile/NKS01X) and [LeetCode](https://leetcode.com/u/NKS01X/).

<details>
<summary>Watch my contribution snake</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NKS01X/NKS01X/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NKS01X/NKS01X/output/github-contribution-grid-snake.svg" />
  <img alt="A snake winds through my GitHub contribution graph" src="https://raw.githubusercontent.com/NKS01X/NKS01X/output/github-contribution-grid-snake-dark.svg" />
</picture>

</details>
