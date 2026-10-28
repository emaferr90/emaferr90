# Hi, I'm Emanuele 👋

**Full-Stack Developer** · Laravel, Svelte & AI agents · Sicily, Italy

I build SaaS platforms with Laravel and take them to production on my own, from the first idea to the deploy on AWS. Queues, realtime, subscriptions and AI copilots are my everyday toolbox. The rest of the time I draw, read way too much, grow bonsai and tinker with 3D printers.

```php
<?php

declare(strict_types=1);

final readonly class Emanuele
{
    public string $role = 'Full-Stack Developer @ Sellouter';

    /** @var list<string> */
    public array $stack = [
        'PHP 8.5', 'Laravel 13', 'Inertia', 'Svelte 5', 'Vue', 'React',
        'PostgreSQL + pgvector', 'Redis', 'AWS',
    ];

    /** @var list<string> */
    public array $ecosystem = ['Horizon', 'Reverb', 'Cashier', 'Pest', 'PHPStan / Larastan'];

    /** @var list<string> */
    public array $ai = ['NeuronAI', 'AWS Bedrock', 'RegoloAI', 'RAG', 'MCP'];

    public function philosophy(): string
    {
        return 'Simple beats clever. Typed, tested, shipped.';
    }
}
```

## What I'm building

- **An analytics platform for Amazon sellers**: vendor catalogue and margins, advertising and targeting, scheduled reports, subscriptions, and an AI copilot that answers in streaming.
- **Agentic apps with NeuronAI on AWS Bedrock**: RAG on pgvector, voice and vision input, human escalation, 2FA and passkeys.
- **A B2B procurement platform** for large electrical contractors: credit-line purchasing, shipping and e-invoicing automation.

Most of my work lives in private repositories, so this page shows only a small part of it.

## How I work

- `declare(strict_types=1)` everywhere, full typing, PHPStan at a high level.
- Pest for tests, Pint for style, CI on every push.
- Business logic in Actions, thin controllers, no premature abstractions.
- Laravel's own primitives first, packages only when they earn their place.

## Off the keyboard

✏️ drawing · 📚 reading · 🌳 bonsai · 🧊 3D printing · ⌚ vintage watches · 🏀 NBA · 🎧 music

## Let's talk

[LinkedIn](https://www.linkedin.com/in/emanuele-ferrauto/)

*Ciao! Parlo italiano, e il mio inglese è tecnico: scrivimi pure in italiano.*
