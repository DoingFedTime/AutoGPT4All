> **This repository is archived.** The scripts below were written in April 2023 for projects that have since changed and no longer work as written.
>
> Known problems in `autogpt4all.sh`: it installs the apt package `docker`, which on Debian and Ubuntu is not the Docker engine (`docker.io` is); it downloads `tokenizer.model` from a Hugging Face page URL (`/blob/`) that returns an HTML page, not the file; it installs some packages with a bare `pip`; and it clones the current head of gpt4all, gpt4all-ui and llama.cpp, not the April 2023 versions it was written for.

# AutoGPT4All
Automatically create your own AI, no API key, No "as a language model" BS, host it locally, so no regulation can stop you! This script also grabs and installs a UI for you, and converts your Bin properly.

I created this because I had to grab all three repos, and review the issues of two of the repos in order to implement fixes for GPT4ALL-UI. This script was my solution to having a "download and run it" kind of script that would allow me to put his amazing AI any computer running some versions of linux quickly. 

"autogpt4all.sh" is the only script that has been tested, and it was tested on Linux Mint. The macOS script, "untested.mac.autogpt4all.sh", has never been tested.

You have been warned. 

** UPDATE **

It's come to my attention that shortly after I posted this script the original GPT4ALL-UI was actually updated to do things like fix the .bin file. 
You can still use this script in spite of that if you want to (use it at your own risk). 


# AutoGPT4ALL-UI

**AutoGPT4ALL-UI** is a script designed to automate the installation and setup process for GPT4ALL and its user interface. The script takes care of downloading the necessary repositories, installing required dependencies, and configuring the application for seamless use. This repository provides a script for Linux (Debian-based) and an untested script for macOS.

# Prerequisites

Before running the script, make sure you have the following prerequisites installed on your system:

- macOS: [Homebrew](https://brew.sh/)
- Linux (Debian-based): `apt` and `sudo`, and a distribution that offers the `python3.11-dev` package (autogpt4all.sh line 29)

# Usage

To use AutoGPT4ALL-UI, follow the steps below:

1. **Download** the script for your operating system from this repository.
    - Linux (Debian-based): `autogpt4all.sh`
    - macOS (untested): `untested.mac.autogpt4all.sh`
2. Open a terminal.
    - Press `Cmd + Space` (macOS) or `Ctrl + Alt + T` (Linux) and type "Terminal" if needed.
3. Navigate to the folder containing the downloaded script.
4. Make the script executable.
    - Type `chmod +x <script_name>` and press `Enter` (replace `<script_name>` with `autogpt4all.sh` or `untested.mac.autogpt4all.sh`).
5. Run the script.
    - Type `./<script_name>` and press `Enter`.
6. Follow the on-screen prompts and instructions to complete the installation process.
7. After the installation is complete, open your browser and visit http://localhost:9600 to access the GPT4ALL user interface.

TL;DR
1. Clone repo.
2. cd into folder
3. chmod +x autogpt4all.sh
4. ./autogpt4all.sh

The script works in `~/Downloads`, clones gpt4all, gpt4all-ui and llama.cpp there, uses `sudo apt` to install packages, and installs Python packages with pip.

# Contributing

Contributions to AutoGPT4ALL-UI are welcome! The script is provided AS IS. I am not doing any updates to it, or any modifications so feel free to run with it and do whatever you want. 

# License

AutoGPT4ALL-UI is released under the GNU General Public License v3.0 (see [LICENSE](LICENSE)).

# Credits

The only reason I could make this is thanks to the following projects, which you should star:
1. GPT4ALL: https://github.com/nomic-ai/gpt4all
2. GPT4ALL-UI: https://github.com/nomic-ai/gpt4all-ui
3. LLama.cpp: https://github.com/ggerganov/llama.cpp
AutoGPT4ALL-UI was created by DoingFedTime. 
Check out my YouTube channel at https://youtube.com/doingfedtime for darknet content (shameless plug).

