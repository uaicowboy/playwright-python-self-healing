This is a **work in progress** lightweight end-to-end test automation framework built with **Python + Playwright**.

It incorporates **self-healing capabilities** powered by **Ollama** running locally.

By using a local Ollama instance (no API keys or external services required), the framework keeps everything private, cost-free while demonstrating a practical, custom AI integration that automatically detects and repairs broken locators or failing steps at runtime.

This approach was chosen over Playwright’s native Healer agents because the official agents currently lack native support for the Python + pytest ecosystem, making a custom local Ollama solution simpler and better suited for this personal portfolio project.
