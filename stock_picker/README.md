# StockPicker Crew

Welcome to the StockPicker Crew project, powered by [crewAI](https://crewai.com). This template is designed to help you set up a multi-agent AI system with ease, leveraging the powerful and flexible framework provided by crewAI. Our goal is to enable your agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**Add your `OPENAI_API_KEY` into the `.env` file**

- Modify `src/stock_picker/config/agents.yaml` to define your agents
- Modify `src/stock_picker/config/tasks.yaml` to define your tasks
- Modify `src/stock_picker/crew.py` to add your own logic, tools and specific args
- Modify `src/stock_picker/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
$ crewai run
```

This command initializes the stock_picker Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Mobile Notifications

The project can send the final stock decision to your phone using `ntfy`.

1. Install the `ntfy` app on your mobile device.
2. Copy `.env.example` to `.env`.
3. Set `NTFY_TOPIC` to a topic name only you know.
4. Open the `ntfy` app and subscribe to that same topic.
5. Run `crewai run`.

When `NTFY_TOPIC` is set, the `push_notification` tool sends the decision to `NTFY_SERVER/NTFY_TOPIC` instead of only writing to `output/push_notifications.log`.

Optional settings:

- `NTFY_SERVER`: Use your own ntfy server instead of `https://ntfy.sh`.
- `NTFY_TOKEN`: Bearer token for authenticated ntfy servers.
- `NTFY_USERNAME` and `NTFY_PASSWORD`: Basic auth alternative to `NTFY_TOKEN`.
- `NTFY_PRIORITY`: Notification priority header.
- `NTFY_TAGS`: Comma-separated ntfy tags.
- `PUSH_NOTIFICATION_URL`: Generic webhook fallback if you prefer another push service.

## Understanding Your Crew

The stock_picker Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

## Support

For support, questions, or feedback regarding the StockPicker Crew or crewAI.
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
