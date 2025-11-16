A Chrome browser extension will be created, connected to an LLM in order to act as a phishing filter/AI helper. This program will be used to assist seniors in understand technology, as well as providing meaningful protection to them. This section will be filled out more as the project progresses

## Project Environment
At the moment, the planned Project Environment includes two separate systems, a simulated client system with the extension loaded on it, and a system hosting the LLM. Overall, the client system will be sending web requests to the LLM system, sending crucial information to the LLM to assist in phishing email detection. The machine hosting the LLM will then respond, having evaluated the information sent by the client system, which the client system will then take to determine further actions.  The backend system will be using Ollama to manage web requests/hosting of the LLM.  

### Environment Diagram
<img width="1320" height="840" alt="Environment Diagram" src="https://github.com/user-attachments/assets/bbaa7ee1-a3e3-4d59-8261-5e58a8bdfe19" />

### Client/Frontend
Placeholder

**User Input:**

test user input

**Emails:**

test emails

**Web Requests to LLM:**

test web requests
### LLM/Backend

I chose Llama as the main driver for this program due to a variety of reasons, including operating requirements, ease-of-use, and ease-of-setup.  There were several other considerations prior to this, which are detailed below.  
* Using TensorFlow - I decided against TensorFlow as it would be an extensive setup, and would require a lot of valuable time that could be directed elsewhere on the project.  
* Tweaking A Previously Established LLM - I found that this route would be best for my project.  It would allow me to tweak an LLM to the projects needs, as well as providing an already-proven baseline that I could work from.  I will be using a tool called "LlaMA-Factory" going forward to enact these tweaks, by importing datasets relevant to the use of the LLM that I have planned.

I decided on using Llama's 3.1 8B model, running through Ollama, to base initial tests of the functionality of my extension of off first. Through testing several basic prompts and how well they ran on the host system, I found that they worked sufficiently well, and would work well to test the project and potentially use for the final product. Using Ollama to host the model allows an easy GUI to access the model from to help make testing easier, as well as allow web requests to the model through Ollama's REST API. Several tests were ran on this using the Windows "curl" functionality, demonstrated successful access to the model.

**Datasets:**

Test datasets

**LLM Responses:**