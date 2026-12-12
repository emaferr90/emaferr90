# Hi, I'm Emanuele 👋

**Full-Stack Developer** · Rust, Laravel & AI agents · Sicily, Italy

I build SaaS platforms and take them to production on my own, from the first idea to the deploy. Lately that means Rust: I'm rewriting the products I work on with [Laravel for Rust](https://laravel.com/rust/docs), keeping Laravel's way of working and gaining a compiler that catches what tests miss. Most of the code is written in pair with Claude Code: I decide what to build and why, the agent writes, and CI decides whether it ships.

```rust
pub struct Emanuele {
    role: &'static str,
    stack: &'static [&'static str],
    ai: &'static [&'static str],
}

impl Emanuele {
    pub const NOW: Self = Self {
        role: "Full-Stack Developer @ Sellouter",
        stack: &[
            "Rust", "Laravel for Rust", "Laravel 13", "Inertia 3", "React 19",
            "TypeScript", "Tailwind 4", "PostgreSQL + pgvector", "Redis", "AWS",
        ],
        ai: &["Claude on Amazon Bedrock", "Claude Code", "NeuronAI", "RAG", "MCP"],
    };

    pub fn philosophy(&self) -> &'static str {
        "Models propose, code disposes. Typed, tested, shipped."
    }
}
```

## What I'm building

- **Quadran, rewritten in Rust**: analytics for Amazon sellers and vendors. Orders, fees, advertising and stock are synced on schedule and kept for two years, with row-level security for every customer's data.
- **Argo**, a personal experiment: a team of AI agents researches the crypto market and proposes trades. A risk engine written in Rust, with hard limits set at compile time, decides what goes through. The models never touch the exchange.
- **Agentic apps with NeuronAI on AWS Bedrock**: RAG on pgvector, voice and vision input, human escalation.
- **A B2B procurement platform** for large electrical contractors: credit-line purchasing, shipping and e-invoicing automation.

Most of my work lives in private repositories, so this page shows only a small part of it.

## How we work, the agent and I

- The rules live in the repository (`AGENTS.md` and the README), not in my head, so every session starts from them.
- Work is tracked in issues (Why / What / Done when), on git-flow: feature branch → `staging` → `main`.
- Done means green: `cargo fmt`, `clippy -D warnings`, tests, type check, lint and build.
- I review every change before it's committed. The agent proposes, I decide.

## Off the keyboard

✏️ drawing · 📚 reading · 🌳 bonsai · 🧊 3D printing · ⌚ vintage watches · 🏀 NBA · 🎧 music

## Let's talk

[LinkedIn](https://www.linkedin.com/in/emanuele-ferrauto/)

*Ciao! Parlo italiano, e il mio inglese è tecnico: scrivimi pure in italiano.*
