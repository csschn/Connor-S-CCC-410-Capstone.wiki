I am currently working on setting up/repairing a PC to use for hosting the LLM for the rest of the project as well on deciding specifically which LLM I would be using.  

* Decided on using Meta's Llama AI, though I am still weighing the options of which version I would like to use
* Researched tool called "LlaMA-Factory" to fine tune the LLM for my use
* Begun repairing PC that will be used for LLM

## Project Environment
At the moment, the planned Project Environment includes two separate systems, a simulated client system with the extension loaded on it, and a system hosting the LLM.  Overall, the client system will be sending web requests to the LLM system, sending crucial information to the LLM to assist in phishing email detection.  The machine hosting the LLM will then respond, having evaluated the information sent by the client system, which the client system will then take to determine further actions.

## LLM Backend
I chose Llama as the main driver for this program due to a variety of reasons, including operating requirements, ease-of-use, and ease-of-setup.  There were several other considerations prior to this, which are detailed below.  
* Using TensorFlow - I decided against TensorFlow as it would be an extensive setup, and would require a lot of valuable time that could be directed elsewhere on the project.  
* Tweaking A Previously Established LLM - I found that this route would be best for my project.  It would allow me to tweak an LLM to the projects needs, as well as providing an already-proven baseline that I could work from.  I will be using a tool called "LlaMA-Factory" going forward to enact these tweaks, by importing datasets relevant to the use of the LLM that I have planned.

