# JasonEmbedded StdLib
Jason Embedded is a spin-off extended version ofthe Jason framework – that provides autonomy, pro-activity, social ability,adaptability, and fault-tolerance to IoT devices. It allows programming agentsdedicated to exchanging KQML messages between different devices andagents dedicated to controlling sensors and actuators and capable of decidingwhen to perceive the environment or yet can define a strategy to gather percep-tions from sensors. Besides, allow the programming of Open MAS, whereagents can move from one system to another using an IoT network.

JasonEmbedded Distributions is composed by ARGO, Communicator, Mailer, and Velluscinum.

#### Read more:
- Pantoja, C.E., Jesus, V.S.d., Lazarin, N.M., Viterbo, J. (2023). __A Spin-off Version of Jason for IoT and Embedded Multi-Agent Systems__. In: Naldi, M.C., Bianchi, R.A.C. (eds) Intelligent Systems. BRACIS 2023. Lecture Notes in Computer Science(), vol 14195. Springer, Cham. [https://doi.org/10.1007/978-3-031-45368-7_25](https://www.researchgate.net/publication/374620450_A_Spin-off_Version_of_Jason_for_IoT_and_Embedded_Multi-Agent_Systems)


## ARGO
[ARGO BDI-agent Architecture](https://argo.chon.group/) is a customized Jason agent architecture, capable of sensing and acting directly in the exogenous environment (physical world) over the [Javino](http://javino.chon.group/) serial communication protocol.


|New Action provided|Description|
|-|-|
|.port(___S___)|Defines a serial communication port with an _IoT low-end device_. Where ___S___ is a literal that represents a serial port (i.e., ttyACM0).|
|.limit(___N___)|Defines an interval for the cycle of environmental perception. Where ___N___ is a positive number (_N>0_) that represents an interval in milliseconds.|
|.percepts(___close___\|___open___)|Listens (_open_) or not (_close_) the environmental perceptions.|
|.act(___O___)|Sends an order to the _IoT low-end device_ to execute. Where ___O___ is a literal that represents an order for the microcontroller to execute.|

#### Read more:
- Pantoja, C.E., Stabile, M.F., Lazarin, N.M., Sichman, J.S. (2016). __ARGO: An Extended Jason Architecture that Facilitates Embedded Robotic Agents Programming__. In: Baldoni, M., Müller, J., Nunes, I., Zalila-Wenkstern, R. (eds) Engineering Multi-Agent Systems. EMAS 2016. Lecture Notes in Computer Science(), vol 10093. Springer, Cham. [https://doi.org/10.1007/978-3-319-50983-9_8](https://www.researchgate.net/publication/311692258_ARGO_An_Extended_Jason_Architecture_that_Facilitates_Embedded_Robotic_Agents_Programming)

- Lazarin, N.M., Pantoja, C.E., Viterbo, J. (2024). __Dealing with the Unpredictability of Physical Resources in Real-World Multi-agent Systems__. In: Rocha, A.P., Steels, L., van den Herik, J. (eds) Agents and Artificial Intelligence. ICAART 2023. Lecture Notes in Computer Science(), vol 14546. Springer, Cham. [https://doi.org/10.1007/978-3-031-55326-4_3](https://www.researchgate.net/publication/378961821_Dealing_with_the_Unpredictability_of_Physical_Resources_in_Real-World_Multi-agent_Systems)

## Communicator
[Communicator BDI-agent Architecture](https://github.com/chon-group/Concierge) is a customized Jason agent architecture, with the ability to communicate with agents from other MAS, which also have Communicator agents. It allow agents from different MAS to interact, exchange knowledge and even collaborate between them. These agent architecture is a client instance of the [ContextNet IoMT Middleware](https://wiki.lac.inf.puc-rio.br/doku.php).


|New Action provided|Description|
|-|-|
|.connectCN(___G___,___E___,___U___)| Joins an IoT network. Where: ___G___ is a literal that represents the FQDN or the network address of an gateway; ___E___ is a number that represents the network port of an gateway; ___U___ is a literal that represents the identification (_RFC 9562 Universally Unique IDentifiers (UUIDs)_) of the device in the network.|
|.disconnectCN|Disconnects at the ContextNet network.|
|.sendOut(___D___,___f___,___M___)|Dispatches a message to another MAS. Where ___D___ is a literal that represents the identification (_UUID_) of the recipient MAS; ___f___ is a KQML illocutionary force (_tell \| untell \| achieve \| unachieve \| askOne \| askAll \| askHow \| tellHow \| untellHow_); ___M___ is a literal that represents the message.|
|.moveOut(___D___,___b___,___A___)|Carries over the agents to other MAS. Where ___D___ is a literal that represents the identification (_UUID_) of the recipient MAS; ___b___ is a bio-inspired protocol (_inquilinism \| mutualism \| predation_); ___A___ is one, all, or a set of agents (i.e., all, agent or \[agent<sub>1</sub>, agent<sub>2</sub>, agent<sub>n</sub>\])|
|||
|.guidance(___w___,___s___,___D___,___t___,___r___)| Defines if a communication or migration can be accepted or rejected. Where: ___w___ is the way that defines if the guidance or policy applies to input or output messages (_input_\|_output_); ___s___ is the scope that defines if a guidance or policy is applied to communication, migration, or both (_communication_\|_migration_\|_all_); ___D___ is a literal that represents the address (_with regex support_) that the guidance applies; ___t___ it the type of message that defines the illocutionary force or bio-inspired protocol of the message (_all \| kqml \|tell \| untell \| achieve \| unachieve \| askOne \| askAll \| askHow \| tellHow \| untellHow \| bioinsp \| inquilinism \| mutualism \| predation_); ___r___ is the resolution that determines if the guidance or policy will accept or drop the communication (_accept_\|_drop_).|
|.policy(___w___,___s___,___t___,___r___)| Defines the accepting or rejecting communication or migration if there isn’t applicable guidance. Where: ___w___ is the way that defines if the guidance or policy applies to input or output messages (_input_\|_output_); ___s___ is the scope that defines if a guidance or policy is applied to communication, migration, or both (_communication_\|_migration_\|_all_); ___t___ it the type of message that defines the illocutionary force or bio-inspired protocol of the message (_all \| kqml \|tell \| untell \| achieve \| unachieve \| askOne \| askAll \| askHow \| tellHow \| untellHow \| bioinsp \| inquilinism \| mutualism \| predation_); ___r___ is the resolution that determines if the guidance or policy will accept or drop the communication (_accept_\|_drop_).|


### Read more
- Freitas, B.P.T., Lazarin, N., Pantoja, C.E., Jatoba, N., Pinto, V., Viterbo, J. (2026). A Migration Control Approach to Improve Security for Open MAS in IoT Networks. In: Mathieu, P., De la Prieta, F. (eds) Advances in Practical Applications of Agents, Multi-Agent Systems, and Computational Social Science: The PAAMS Collection. PAAMS Workshop 2025. Lecture Notes in Computer Science(), vol 16031. Springer, Cham. DOI: 10.1007/978-3-032-07638-0_21 https://www.researchgate.net/publication/393007596

- Souza de Jesus, Vinicius & Pantoja, Carlos. (2025). __Comunicabilidade e Mobilidade Entre Sistemas Multiagentes Embarcados e Distribuídos__. Dissertação (mestrado) - Instituto de Computação, Universidade Federal Fluminense (UFF). Niterói https://doi.org/10.13140/RG.2.2.10479.96163. 

- PINTO, Vinicius Machado; JATOBA, Nicolas da Silva; LAZARIN, Nilson Mori. __A proposal for migration policies for an agent society__. In: WORKSHOP-SCHOOL ON AGENTS, ENVIRONMENTS, AND APPLICATIONS (WESAAC), 17. , 2023, Pelotas/RS. Anais [...]. Porto Alegre: Sociedade Brasileira de Computação, 2023 . p. 8-13. ISSN 2326-5434. DOI: https://doi.org/10.5753/wesaac.2023.33444.

- Souza de Jesus, Vinicius & Bezerra, Eduardo & Pantoja, Carlos. (2020). __Transporte de Agentes Cognitivos Baseado nos Conceitos de Relações Ecológicas__. Projeto Final (Graduação) - Centro Federal de Educação Tecnológica Celso Suckow da Fonseca (Cefet/RJ). http://doi.org/10.13140/RG.2.2.15497.42086. 

- NUNES, Palloma da S. M.; ALMEIDA, Igor M. de; PICANÇO, Thiago C.; PANTOJA, Carlos E.; SAMYN, Leandro M.; JESUS, Vinicius S. de; MANOEL, Fabian C. P. B.. __Exploring Communication Between Embedded Multi-Agent Systems in Smart Environments for IoT: A Proposed Laboratory__. In: WORKSHOP-SCHOOL ON AGENTS, ENVIRONMENTS, AND APPLICATIONS (WESAAC), 12. , 2018, Fortaleza/CE. Anais [...]. Porto Alegre: Sociedade Brasileira de Computação, 2018 . p. 238-243. ISSN 2326-5434. DOI: https://doi.org/10.5753/wesaac.2018.33272.


## Mailer
[Mailer BDI-agent Architecture](https://mailer.chon.group/) to allow agents to communicate based on email exchange. The proposed architecture allows agents from an MAS to communicate with other agents. It also allows humans to interact with agents by sending and receiving emails (IMAP and SMTP).

|New Action provided|Description|
|-|-|
|.mailer.credentials(___E___,___K___)|Set email credentials. Where ___E___ is a string that represents the email account (e.g., "_agent@example.com_"); ___K___ is a string that represents the e-mail password.|
|.mailer.eMailService(\[___I___,___p___\],\[___O___,___q___\])|Set email provider configurations. Where ___I___ is a string that represents the FQDN of the input e-mail server (e.g., "_imap.example.com_"); ___p___ is a literal that represents the input protocol (e.g., _imaps_); ___O___ is a string that represents the FQDN of the output email server(e.g., "_smtp.example.com_"); ___q___ is a literal that represents the output protocol (e.g., _smtpOverTLS_).|
|.mailer.sendEMail(___D___,___f___,___M___)|Dispatches a email message to another MAS or Human. Where ___D___ is a literal that represents the destination email recipient; ___f___ is a illocutionary force (_tell \| untell \| achieve \| unachieve_); ___M___ is a literal that represents the message.|

### Read more
- Lazarin, N.M., de Souza, J.P.B., Pantoja, C.E., Alexandre, T., Viterbo, J. (2025). __Human and BDI-Agent Interaction via KQML Messages over IMAP and SMTP__. In: Mathieu, P., De la Prieta, F. (eds) Advances in Practical Applications of Agents, Multi-Agent Systems, and Digital Twins: The PAAMS Collection. PAAMS 2024. Lecture Notes in Computer Science(), vol 15157. Springer, Cham. [https://doi.org/10.1007/978-3-031-70415-4_15](https://www.researchgate.net/publication/385919487_Human_and_BDI-Agent_Interaction_via_KQML_Messages_over_IMAP_and_SMTP)


- Souza, João & Pantoja, Carlos & Lazarin, Nilson. (2023). __Comunicação entre SMA Embarcados: Uma Arquitetura Baseada em Protocolos da Camada de Aplicação__. Projeto Final (Graduação) - Centro Federal de Educação Tecnológica Celso Suckow da Fonseca (Cefet/RJ). http://doi.org/10.13140/RG.2.2.21002.44481

## Velluscinum

[Velluscinum Middleware](https://velluscinum.chon.group) allows using digital assets in the relationships between cognitive agents to represent the transfer of funds, registration of ownership of artifacts, declaration of promises or agreements, and dissemination of knowledge.
It comprises several new internal actions that operate in the agents’ dimension, allowing them to manipulate assets and wallets directly in the DLT. So, the agents can create and transfer divisible and indivisible assets and manage digital wallets on a permissioned DLT (BigChainDB).

|New Action provided|Description|
|-|-|
|.velluscinum.buildWallet(___w___)|Generates a digital wallet and returns the belief: _w(___P___,___Q___)_. Where ___P___ e ___Q___ are literals that represent the agent's key pair.|
|.velluscinum.deployNFT(___S___,___P___,___Q___,___I___,___M___,___b___)| Registers an asset and returns the belief: _b_(___A___). Where ___A___ is a literal that represents a indivisible asset; ___S___ is a literal that represents the address of a DLT node; ___P___ and ___Q___ are literals that represent the agent's key pair; ___I___ is a key-value array that represents the immutable data of an asset; ___M___ is a key-value array representing asset or transaction metadata;|
|.velluscinum.transferNFT(___S___,___P___,___Q___,___A___,___R___,___M___,___b___)| Transfers an asset and returns the belief: _b_(___T___). Where ___T___ is a literal that represents a transaction performed in the DTL; ___S___ is a literal that represents the address of a DLT node; ___P___ and ___Q___ are literals that represent the agent's key pair; ___A___ is a literal that represents a indivisible asset; ___R___ is a literal that represents the public key of a recipient agent; ___M___ is a key-value array representing asset or transaction metadata;|
|.velluscinum.deployToken(___S___,___P___,___Q___,___I___,___V___,___b___)| Creates ___V___ units from an asset, returns the belief: _b_(___C___). Where ___C___ is a literal that represents a divisible asset; ___S___ is a literal that represents the address of a DLT node; ___P___ and ___Q___ are literals that represent the agent's key pair; ___I___ is a key-value array that represents the immutable data of an asset.|
|.velluscinum.transferToken(___S___,___P___,___Q___,___C___,___R___,___V___,___b___)| Transfers ___V___ units of ___C___ and returns the belief: _b_(__T__). Where ___T___ is a literal that represents a transaction performed in the DTL; ___S___ is a literal that represents the address of a DLT node; ___P___ and ___Q___ are literals that represent the agent's key pair; ___C___ is a literal that represents a divisible asset; ___R___ is a literal that represents the public key of a recipient agent; ___V___ is a literal that represents the number of parts of a ___C___.|
|.velluscinum.stampTransaction(___S___,___P___,___Q___,___T___) | Stamps a transaction (___T___). Where ___S___ is a literal that represents the address of a DLT node; ___P___ and ___Q___ are literals that represent the agent's key pair.|
|.velluscinum.tokenBalance(___S___,___P___,___Q___,___C___,___q___)|Check the wallet ___Q___ and return the belief: _q_(___C___,___V___). Where ___C___ is a literal that represents a divisible asset; ___V___ is a literal that represents the number of parts of a ___C___; ___S___ is a literal that represents the address of a DLT node; ___P___ and ___Q___ are literals that represent the agent's key pair.|

### Read more
- Mori Lazarin, N., Machado Coelho, I., Pantoja, C.E., Viterbo, J. (2023). __Velluscinum: A Middleware for Using Digital Assets in Multi-agent Systems__. In: Mathieu, P., Dignum, F., Novais, P., De la Prieta, F. (eds) Advances in Practical Applications of Agents, Multi-Agent Systems, and Cognitive Mimetics. The PAAMS Collection. PAAMS 2023. Lecture Notes in Computer Science(), vol 13955. Springer, Cham. [https://doi.org/10.1007/978-3-031-37616-0_17](https://www.researchgate.net/publication/372282299_Velluscinum_A_Middleware_for_Using_Digital_Assets_in_Multi-agent_Systems)