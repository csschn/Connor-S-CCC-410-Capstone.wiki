This week I continued to work on setting up the usage of the Llama llm model, and learned the syntax of several crucial interactions with the model.  

* Downloaded Ollama, which I used to access the Llama 3.1 model running locally on my machine.  I tested basic prompts and how well they ran, overall finding good functionality.
* Cloned LlaMA-Factory repository, but ran into some errors that I am working on resolving.  Once that has been fixed, I will be fine tuning the Llama 3.1 model then loading it into Ollama to use with the chrome extension
* Practiced requests to models running on my local machine via Ollama localhost.  Found that I can make requests to/interact with the model over a local port that will likely be used with the chrome extension at a later date to make requests regarding phishing emails.  

## Project Environment
Building on last weeks statements regarding the Project Environment, the backend system will now be using Ollama to handle hosting the LLM as well as managing web requests through Ollama's REST API.  

## LLM Backend
I decided on using Llama's 3.1 8B model, running through Ollama, to base initial tests of the functionality of my extension of off first.  Through testing several basic prompts and how well they ran on the host system, I found that they worked sufficiently well, and would work well to test the project and potentially use for the final product.  Using Ollama to host the model allows an easy GUI to access the model from to help make testing easier, as well as allow web requests to the model through Ollama's rest API.  Several tests were ran on this using the Windows "curl" functionality, demonstrated successful access to the model.  