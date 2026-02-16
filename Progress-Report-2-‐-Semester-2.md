The past few weeks' work has consisted of:
* Finishing the Installation of Llama-Factory
* Working on Web-Requests
* Developing the Extension

## Project Environment
The project environment has not changed since the last progress report.  

## Llama-Factory Installation on Windows
I had to install several different prerequisites before getting a complete installation, such as Python, PyTorch, and huggingface-cli.  Once these were installed, I downloaded Llama-Factory again and had no issues getting it started, and successfully booted into the web GUI.  I am now waiting on access to the Llama3.1 repository on HuggingFace to continue this process, and getting the LLM trained.  

## Dataset Research
While looking through HuggingFace, I found several phishing/spam datsets that had already been formatted for use by an LLM, and I downloaded [this one](https://huggingface.co/datasets/ealvaradob/phishing-dataset) to be used once I have access to the LLM repository.  

## Extension Development
I recently restarted development with the extension, and now have a basic one designed and working.  I have a text input box, as well as a button to begin testing of web requests to a temporary LLM I am hosting on my machine.  While I have not had success with the web requests directly from the chrome extension, I have repeatedly had success doing so from Postman, which has allowed me to test different formats for web requests, and I have repeatedly got responses from the hosted LLM, showing that it is working.  

<img width="1267" height="786" alt="image" src="https://github.com/user-attachments/assets/5d02c921-68c5-4a9d-a515-870babb0382e" />
