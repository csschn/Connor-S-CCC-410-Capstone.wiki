A Chrome browser extension will be created, connected to an LLM in order to act as a phishing filter/AI helper. This program will be used to assist senior citizens in understanding technology, as well as providing meaningful protection to them.  Further, more specified demonstrations/steps in creating this project will be added to this as the project development continues.  

## Project Environment
At the moment, the planned Project Environment includes two separate systems, a simulated client system with the extension loaded on it, and a system hosting the LLM. Overall, the client system will be sending web requests to the LLM system, sending crucial information to the LLM to assist in phishing email detection. The machine hosting the LLM will then respond, having evaluated the information sent by the client system, which the client system will then take to determine further actions.  The backend system will be using Ollama to manage web requests/hosting of the LLM.  

### Environment Diagram
<img width="1320" height="840" alt="Environment Diagram" src="https://github.com/user-attachments/assets/bbaa7ee1-a3e3-4d59-8261-5e58a8bdfe19" />

## Project Development/Functions

### Client/Frontend

Prior to beginning the creation of the extension, I reviewed several resources Google had to offer regarding the development of extensions for its browser, Google Chrome. Furthermore, I researched the languages that would be required to program this, including HTML/CSS and JavaScript, and the potential IDEs that I would use to create this project.  To continue preparing, I practiced creating extensions by following Google's guide to creating a first, "Hello World" extension. It demonstrated the basic workflows for a chrome extension, such as the creation of a "manifest.json", and setting up the project environment within a dedicated folder. To test the extension, I was able to navigate to an address on my Chrome browser, "chrome://extensions/", where I was then able to load the unpacked version of my extension, testing its functionality. 

After completing the instruction for the initial extension, I began work on the extension for the project, creating a directory to hold the files, as well as a basic UI to test functionality and connection to the backend. This was done through the use of HTMl/CSS and JavaScript, using VSCode as the IDE.  One of the most important parts of the extension, the "manifest.json" file, was created.  This file defines permissions and basic important functionalities of the extension.  

The below table code demonstrates the contents of the manifest file:

    ````
    {
  "name": "Anti-Phishing Extension",
  "description": "Extension targeting potential phishing emails",
  "version": "1.0",
  "manifest_version": 3,
  "action": {
    "default_popup": "popup.html",
    "default_icon": "phishingicon.png"
  },
  "background": {
    "service_worker": "background.js"
  },
  "host_permissions": [
    "http://127.0.0.1/*"
  ]
}
    ````


Further testing as the extension is developed will also use the "chrome://extensions/" URL, allowing for easy debugging during the development process.  
The final iteration of the extension will include an accessible UI for the user to interact with, and background processes that check emails the user receives and notify the user of suspicious emails, taking preventative security measures in response to likely phishing emails.
  
**User Input:**

Through an interactive part of the extension, users will be able to pose questions to the LLM, regarding actions the LLM has taken or general questions about internet safety.  These questions will be part of the input sent to the LLM through web requests.  The extension will then process the response, and display it to the user within the extension.  

**Emails:**

Emails sent to the user will be gathered, and sent to the LLM for further analysis.  The LLM will review the email, and will be prompted to generate a score on a scale of 0-100 on the likelihood of the email being a phishing email.  The score received by the client will then be used to decide whether or not to block the email, and if protective measures should be taken for the user.  

**Web Requests to LLM:**

Web requests to the LLM will include prompts containing the user's emails and questions, and will be facilitated through a JavaScript program included with the extension.

### LLM/Backend

I chose Llama as the main driver for this program due to a variety of reasons, including operating requirements, ease-of-use, and ease-of-setup.  There were several other considerations prior to this, which are detailed below.  
* Using TensorFlow - I decided against TensorFlow as it would be an extensive setup, and would require a lot of valuable time that could be directed elsewhere on the project.  
* Tweaking A Previously Established LLM - I found that this route would be best for my project.  It would allow me to tweak an LLM to the projects needs, as well as providing an already-proven baseline that I could work from.  I will be using a tool called "LlaMA-Factory" going forward to enact these tweaks, by importing datasets relevant to the use of the LLM that I have planned.

I decided on using Llama's 3.1 8B model, running through Ollama, to base initial tests of the functionality of my extension of off first. Through testing several basic prompts and how well they ran on the host system, I found that they worked sufficiently well, and would work well to test the project and potentially use for the final product. Using Ollama to host the model allows an easy GUI to access the model from to help make testing easier, as well as allow web requests to the model through Ollama's REST API. Several tests were ran on this using the Windows "curl" functionality, demonstrated successful access to the model.

**Datasets:**

Before integrating datasets with the LLM, we must first download LlaMA-Factory and get it running.  Llama-Factory will be used to tweak the pre-established Llama LLM with datasets related to this projects purpose.  LlaMA-Factory allows for easy tweaking of LLMs within a GUI, and can be found [here](https://github.com/hiyouga/LLaMA-Factory).

Datasets for this project will be chosen through strict review, making sure the of the quality of the data within them and how well they will work with the LLM.  

**LLM Responses:**

The LLM will respond depending on the action being taken through the client.  For a question being asked through the extension window, the LLM will respond like a chatbot, responding to the user's question, which is sent back to the client and displayed in an accessible format.  For routine email screening, the LLM will be prompted to respond with a single score from 0-100, depending on how likely the email is a phishing email.  Several prompts will be tested, determining which prompt works to achieve the best results from the LLM.