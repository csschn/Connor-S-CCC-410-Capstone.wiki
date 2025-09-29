# Review Of Prior Work on LLM-Integrated Phishing Email Browser Extensions

There have been several different similar browser extensions created in the past for varying, slightly different purposes.  Integrating LLMs in different applications is nothing new;  there are several different applications for the purpose of preventing phishing emails integrating LLMs to discern what is or what is not a phishing email.  The issue that this capstone is looking to solve is that these tools are often geared towards younger generations who have lived with this type of technology most of their lives.

One of these such extensions/applications that have been made previously is called "Bye! The Gmail Blocking Extension".  This is marketed as a solution for individuals or small businesses, with their free services allowing the license to only work for one email address, and their paid solution allowing for 10 gmail accounts to have access to the extension through said license.  This mainly works through a mechanic of "blocking" emails that the user does not want to interact with, and removing/containing the unwanted emails.  This application is useful in understanding the usage of extensions, especially when it comes to mail/blocking unwanted emails, but does not automatically block emails based off of their contents and ability to be a threat automatically, rather than the manual decision by a user to block an email.  [1]

Another one of these applications is a program called "Abnormal.ai", which uses "Behavioral-Based AI" to detect phishing emails and prevent them from reaching the recipient. The application also uses several different "AI Security Agents" to assist in its services, such as an "AI Phishing Coach and "AI Data Analyst" agents in its day-to-day operations.   Like "Bye!", this program is very much marketed as an application for organizations, with the website listing several Fortune 500 companies that use them. [2]

As a final example of these applications, the Stalwart LLM Classifier, as part of an addition to the larger "Stalwart" program.  This part of the program works by "...sending a prompt, which can be customized, to the AI model along with the subject and body of the email.  The default prompt instructs the AI model to categorize the email...".  This is similar to the plan for this capstone, and offers a solution that could be used to further the project, the use of AI.  In this case, it is being used to determine whether or not an email is a threat or not a threat.  This does not discuss the use, like considered for this project, of AI as a teaching tool for the older generation who may have trouble understanding exactly what the tool is even doing.  [3]

This resource describes the creation of a "...spam detection model with pre-trained LLM..." .  It discusses how the use of these filters adds to a streamlined process for the user, and enhances security, preventing users from clicking/downloading things from malicious emails by stopping the emails from ever reaching them.  This program uses Kaggle, a dataset API, to download phishing datasets and train the LLM based on them.  Using the LLM, the author then makes predictions on potential spam emails using the LLM.  While this focuses on the use of LLM and integrating it in this way, this does not discuss incorporating it into an easily accessible Chrome extension for the average user.  [4]

On the GASA webpage, the author discusses a potential method for an LLM phishing detection system for webpages.  It splits it in two phases, Phase 1, Brand Identification, where the LLM attempts to verify the brand that the website is supposedly from, and Phase 2, where the LLM attempts to identify the domain name in the URL.  Overall the author found that multimodal LLMs had a very high detection rate when it came to phishing webpages.  The work was helpful as it described the usage of LLMs in conjunction with phishing, but in this case it was only done with webpages, not emails.  [5]   

The author of this resource discusses using Google Colab to run "...LLM-based analyses" to analyze potential phishing emails.  The use of Ollama is also mentioned, with it being used to manage LLMs.  This work is very beneficial, as it provides a baseline and potential route to follow regarding learning how to use a trained LLM to analyze emails for potential phishing threats, though it does not cover the use of these programs in a consumer-based format.  [6]


## References: 

[1] “Bye! The Gmail Blocking Extension.” BYE! Gmail Blocking Extension, www.byeextension.com/. Accessed 29 Sept. 2025. 

[2] “Cloud Email Security - Block Malicious Email Attacks.” Abnormal AI, 2023, abnormal.ai/.

[3] “LLM Classifier | Stalwart Labs.” Stalw.art, 2025, stalw.art/docs/spamfilter/llm/. Accessed 29 Sept. 2025.

[4] Tyagi, Varun. “Introducing the Spam Detection Model with Pre-Trained LLM.” Medium, 20 Mar. 2024, medium.com/@varun.tyagi83/introducing-the-spam-detection-model-with-pre-trained-llm-3eb1f8186ba1. Accessed 29 Sept. 2025.

[5] Dinil Mon Divakaran. “Multimodal LLMs for Phishing Detection.” GASA, 18 Feb. 2025, www.gasa.org/post/multimodal-llms-for-phishing-detection.

[6] “Leveraging LLMs for Phishing Email Detection.” Llmforcyber.com, 2024, www.llmforcyber.com/blog/leveraging-llm-for-phishing-email-detection. Accessed 29 Sept. 2025.

‌
‌
‌
‌
‌