# Welcome to the LLM-Play Wiki

**LLM-Play** is an open-source collaborative gym designed to explore, benchmark, and evolve the capabilities of large language models (LLMs) through reinforcement learning (RL) environments. This Wiki provides detailed documentation for contributors, developers, and researchers looking to engage with the platform.

---

## Introduction
LLM-Play empowers the AI community to submit and test novel RL challenges tailored to language models. Inspired by [Andrej Karpathy's vision](https://x.com/karpathy/status/1884676486713737258), our mission is to construct a diverse gym of RL environments that reveal the hidden cognitive strategies of LLMs.

## Getting Started
1. **[Explore the Repository](https://github.com/pszjmb1/llm-play):** Dive into the codebase and start contributing.
2. **[Set Up Your Development Environment](./Supabase-Setup):** Follow the Supabase setup guide to configure your backend.
3. **Run the Project Locally:**
   ```bash
   git clone https://github.com/pszjmb1/llm-play.git
   cd llm-play
   npm install
   npm run dev
   ```
4. **Access the App:** Visit `http://localhost:3000` to explore the platform.

## Contributing
We welcome contributions from developers, researchers, and enthusiasts. Learn how to get involved by reviewing our [Contribution Guidelines](https://pszjmb1.github.io/llm-play/CONTRIBUTING.md).

- **Report Issues:** Use GitHub Issues for bug reports and feature requests.
- **Join Discussions:** Engage with the community on [GitHub Discussions](https://github.com/pszjmb1/llm-play/discussions).
- **Submit Pull Requests:** Follow our code style and ensure your changes pass all tests.

## Architectural Decision Records (ADRs)
We use **Architectural Decision Records (ADRs)** to document significant technical choices. ADRs capture the context, decision, alternatives considered, and business value of architectural decisions.

- **[View ADRs](./Architectural-Decision-Records)**: Explore the documented decisions shaping LLM-Play.
- **Creating ADRs:** Follow the [ADR Template](./Architectural-Decision-Records#adr-template) to document new decisions.

## [Technical Documentation](#)
This Wiki should be used sparingly, just as a high-level index to the real [docs](https://github.com/pszjmb1/llm-play/tree/main/docs) which cover:
- **API Integration:** How to integrate new LLM APIs.
- **Database Schema:** Database table structures and relationships.
- **Edge computing and middlewear:** The APIs that we can serve.
- **Environment Submission:** Guidelines for contributing RL environments.

The real docs are served as [Github Pages](https://pszjmb1.github.io/llm-play/). These are [Jekyll](https://jekyllrb.com/) formatted files which can be served locally too using `bundle exec jekyll serve` from within the local `llm-play/docs` folder.

## Community Engagement
Join our global community of AI enthusiasts:
- **[GitHub Discussions](https://github.com/pszjmb1/llm-play/discussions):** Share ideas, ask questions, and collaborate.
- **Hackathons and Events:** Participate in upcoming community events.
- **Voting and Feedback:** Influence platform development through community voting.

## Roadmap
Our [Roadmap](https://pszjmb1.github.io/llm-play/ROADMAP) outlines both short-term and long-term goals for LLM-Play:

- **Short-Term Goals:** UI enhancements, LLM API integrations, and community voting features.
- **Long-Term Goals:** Multi-agent RL support, advanced analytics dashboards, and gamification of contributions.

---

**Let's unlock the future of AI together. Welcome to LLM-Play!**