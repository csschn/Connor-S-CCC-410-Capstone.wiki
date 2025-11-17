A Chrome browser extension will be created, connected to an LLM in order to act as a phishing filter/AI helper. This program will be used to assist seniors in understand technology, as well as providing meaningful protection to them. This section will be filled out more as the project progresses

## Project Environment
At the moment, the planned Project Environment includes two separate systems, a simulated client system with the extension loaded on it, and a system hosting the LLM. Overall, the client system will be sending web requests to the LLM system, sending crucial information to the LLM to assist in phishing email detection. The machine hosting the LLM will then respond, having evaluated the information sent by the client system, which the client system will then take to determine further actions.  The backend system will be using Ollama to manage web requests/hosting of the LLM.  

### Environment Diagram
<img width="1320" height="840" alt="Environment Diagram" src="https://github.com/user-attachments/assets/bbaa7ee1-a3e3-4d59-8261-5e58a8bdfe19" />

### Client/Frontend

Prior to beginning the creation of the extension, I reviewed several resources Google had to offer regarding the development of extensions for its browser, Google Chrome. Furthermore, I researched the languages that would be required to program this, including HTML/CSS and JavaScript, and the potential IDEs that I would use to create this project.  To continue preparing, I practiced creating extensions by following Google's guide to creating a first, "Hello World" extension. It demonstrated the basic workflows for a chrome extension, such as the creation of a "manifest.json", and setting up the project environment within a dedicated folder. To test the extension, I was able to navigate to an address on my Chrome browser, "chrome://extensions/", where I was then able to load the unpacked version of my extension, testing its functionality. 

After completing the instruction for the initial extension, I began work on the extension for the project, creating a directory to hold the files, as well as a basic UI to test functionality and connection to the backend. This was done through the use of HTMl/CSS and JavaScript, using VSCode as the IDE.  One of the most important parts of the extension, the "manifest.json" file, was created.  This file defines permissions and basic important functionalities of the extension.  The below table demonstrates important lines within the file, and their purpose relating to the extension being created.  

**User Input:**

Through an interactive part of the extension, users will be able to pose questions to the LLM, regarding actions the LLM has taken or general questions about internet safety.  These questions will be part of the input sent to the LLM through Web Requests.  The extension will then process the response, and display it to the user within the extension.  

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