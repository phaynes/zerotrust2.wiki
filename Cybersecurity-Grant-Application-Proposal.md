# Operationalizing ZT2 and Shared AI: Democratizing Cybersecurity for Universal Protection

****BLUF****: Zero Trust^2 (ZT2) amplifies traditional Zero Trust cybersecurity by adding the concept of safety models. This approach leverages data collected from Zero Trust boundaries, contributing to shared AI safety and security models pertinent to specific safety groups. The AI chat interface at the ZT2 network control plane provides the ability to query the overall safety and security risk environments and set a tailored risk posture. The pilot application aims to generate shared AI ZT2 models across the internet, specifically focusing on citizen-corporate web system interfaces, with potential expansion into data centers.

Compared to traditional security strategies, such as shared intelligence databases, shared AI ZT2 models avoid the necessity for global scale datasets, thus mitigating privacy concerns and high maintenance costs of large data centers. Importantly, this approach extends high-end cyber protection to ordinary citizens, often overlooked in existing approaches.

**Research Inquiry and Funding Proposal**: The investigator has an extensive background in the economic statistical processing of global-scale datasets to derive crucial cybersecurity outcomes (e.g., processing data from 10% of global mobile phones daily for a quarter). 

**Key research question:** How can we economically scale global AI models to inform the development of sustainable business models and effective scale-up strategies? 
Grant support is sought to advance this research.


The digital landscape is constantly evolving, making cybersecurity an ongoing concern for both private and public sector organizations. The reality is, cybersecurity threats are not just mere headlines but are ever-present, compelling defenders to stay ahead of the curve. With the advent of Artificial Intelligence (AI), there lies an urgent need for bolstering cybersecurity capabilities to match the rapid pace of AI development. The pivotal query is not 'if' we should leverage AI for this purpose, but 'how' to optimize it for maximum protection.

One plausible method includes utilizing AI to establish a shared threat intelligence model. This model could accumulate data from various platforms, producing real-time datasets for fine-tuning risk models. As opposed to existing methodologies requiring extensive threat databases and dedicated fraud teams, this AI-driven solution necessitates only the trained model and a significantly smaller team. Despite the evident advantages, such a model offers little insight into protective strategies against threats.

On the contrary, risk-averse entities like the US Department of Defense are swiftly implementing hardened containers and the notion of a continued Authority to Operate (cATO), based on multiple security standards (e.g., NIST RFM SP 800-53). Shared AI models can considerably simplify the integration of these technologies into governments and enterprises. However, while this approach represents best practice, it doesn't adequately shed light on the threat environment, nor does it aid those with less mature cybersecurity postures. Sharing best practices or threats can become particularly challenging when dealing with classified or sensitive data.

This proposal recommends a middle-ground approach—extending the concept of Zero Trust networks to include safety/security models derived from live systems. These models would serve as training data for creating a shared AI model, providing a real-time view of the cyber threat landscape and assessing actual system security postures. While offering detailed visibility of system specifics and security environments, this approach ensures the concealment of different environments' unique elements.

Cyber Defenders could regularly import the shared AI model to adjust risk detection and posture setting, which would be controllable via a chat query interface.

![Figure 1 - Zero Trust Cycle](https://raw.githubusercontent.com/phaynes/zerotrust3/main/docs/images/zt3-cycle.png)

# Grant Funding Application:
The grant funding will be allocated towards developing an Apache-licensed, open-source Proof of Concept (PoC) to showcase the salient features of this approach. The project encompasses:

1. Adapting the Rust Linkerd2-proxy[[1]](https://github.com/linkerd/linkerd2-proxy/tree/main/linkerd2-proxy) to create a Zero Trust Interface for enforcing network boundaries and specific HTTP query rules.
1. Implementing a basic website with simplified page fingerprinting rules.
1. Establishing a rules engine to monitor environmental risk over time.
1. Generating AI training datasets based on risk environment.
1. Implementing data scanning rules using the ACSC ISM [[2]](https://www.cyber.gov.au/sites/default/files/2023-03/Information%20Security%20Manual%20-%20%28March%202023%29.pdf) as the standard reference for risks within the environment.
1. Exporting internal threat rules.
1. Enabling queries through the OpenAI API to monitor the internal system risk environment, calibrate basic rule settings, and provide recommendations on adjusting external risk settings.

The PoC system will illustrate how this approach can be seamlessly incorporated into any system to establish a scalable shared AI Model.

# Collaborative Assistance:
Despite its relatively narrow scope, the proposed PoC is a technically complex undertaking. Depending on other applicants, I would greatly appreciate introductions and potential collaboration opportunities with fellow defenders.

Through the shared vision of a secure AI-driven future, I am confident that this project, backed by the Cybersecurity Grant Program, will significantly contribute to enhancing defensive cybersecurity technologies.

Thank you for considering my proposal. I look forward to the opportunity to work collectively towards a safer cyber future.
