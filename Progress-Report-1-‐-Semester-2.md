The past few weeks' work has consisted of:
* Research into useable datasets
* Migrating Work to a New PC
* Downloading and setting up Llama-Factory

## Project Environment
Other than moving to a new device with different specs, the overall project environment has not changed.  

## Llama-Factory Installation on Windows
In order to install Llama-Factory, you first need to install the latest version of python, found [here](https://www.python.org/downloads/).  After doing so, install pip if it did not come with the Python installation.  From there, follow Llama-Factory's installation guide found [here](https://github.com/hiyouga/LlamaFactory?tab=readme-ov-file#getting-started).  I will create a comprehensive setup document once I am sure the installation is correct, and the training of the LLMs is working.  

## Dataset Research
While looking at potential datasets, I found one that focuses on phrases and individual emails used in phishing attempts, which may help provide a more comprehensive instead of cookie cutter approach to reviewing emails.  Rather than looking at the email as a whole, the LLM will be looking at specific phrases/methods to determine whether or not the email is suspicious.  The dataset is located at [this link](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset/data).  While choice of dataset is not final, this will likely be part of the final LLM training.  