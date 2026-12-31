<p>
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/hero-dark-phone.svg">
    <source media="(max-width: 600px)" srcset="./assets/hero-light-phone.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img src="./assets/hero-light.svg" width="100%" alt="Paulo Emmanuel, Senior Software Engineer. I ship software, and make AI understand your business.">
  </picture>
</p>

I am a senior software engineer from Brazil. I take web products from the first commit to production, and I build the harness that keeps AI agents reliable once they get there.

**[LinkedIn](https://www.linkedin.com/in/devpauloemmanuel/)** &nbsp;·&nbsp; **[Email](mailto:pauloemmanuelferreira@gmail.com)** &nbsp;·&nbsp; **[Local Tutor](https://github.com/pauloemmanuel/local-tutor)**

<table>
  <tr>
    <td width="56"><img src="./assets/build.svg" width="56" alt=""></td>
    <td><strong>Build</strong><br>Full-stack products: the interface, the API and the database behind them.</td>
  </tr>
  <tr>
    <td width="56"><img src="./assets/ship.svg" width="56" alt=""></td>
    <td><strong>Ship</strong><br>Deployment is part of the work. A feature is done when it runs in production.</td>
  </tr>
  <tr>
    <td width="56"><img src="./assets/harness.svg" width="56" alt=""></td>
    <td><strong>Harness AI</strong><br>I make AI understand your business: the right context, the right tools, checks on its answers and a way to recover.</td>
  </tr>
</table>

## Featured project

<p>
<a href="https://github.com/pauloemmanuel/local-tutor">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/local-tutor-dark-phone.svg">
    <source media="(max-width: 600px)" srcset="./assets/local-tutor-light-phone.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/local-tutor-dark.svg">
    <img src="./assets/local-tutor-light.svg" width="100%" alt="Local Tutor: speak English for work, with a tutor that never leaves your Mac. The student says: It depends of the client. The app corrects it to: depends on. The tutor answers: And what does the client need first?">
  </picture>
</a>
</p>

**Speak English for work, with a tutor that never leaves your Mac.** Local Tutor is a live voice call with an AI English teacher. It corrects you as you talk, works on your pronunciation and writes lessons from your own mistakes. It runs on Apple Silicon and, after the first download, works offline.

The teacher is a small 4B model. The harness around it does the rest:

- **Checked answers.** Lessons come back as JSON, and code checks them. If one fails, the model writes it again, with three tries in total.
- **Short context, long memory.** A small graph links past mistakes, lessons and notes. Only the few facts related to the current sentence reach the model.
- **A memory guard.** Before a model loads, the app measures free memory. If the model does not fit, it says so instead of slowing down the Mac.
- **Pictures without an image model.** The teacher picks the people, objects and mood of a scene. Code checks the choice and draws it as SVG.

**[See the code →](https://github.com/pauloemmanuel/local-tutor)**

<br>

<sub>**Works with** &nbsp; JavaScript · React · Vue · Node.js · PHP · Laravel · PostgreSQL · Python · FastAPI · MLX · Tailwind · HTML · CSS</sub>

<sub>*Those who carry their own light will never be left in the dark.*</sub>
