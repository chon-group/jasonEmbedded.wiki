This project presents an extension of the [Jason framework](https://jason-lang.github.io/) for developing Embedded MAS with BDI agents capable of controlling hardware, communicating, and moving between IoT devices capable of dealing with fault tolerance.

|![](.imgs/schema.png)|
|:-:|
|Embedded artificial intelligence in Internet of Things (IoT) devices is presented as an option to reduce connectivity dependence, allowing decision-making directly at the edge computing layer.The Multi-agent Systems (MAS) embedded into IoT devices enables, in addition to the ability to perceive and act in the environment, new characteristics like pro-activity, deliberation, and collaboration capabilities to these devices. A few new frameworks and extensions enable the construction of agent-based IoT devices. However, no framework allows constructing them with hardware control, adaptability, and fault tolerance, besides agents’ communicability and mobility.|


### Demonstration
|[![](.imgs/youtube1.png)](https://youtu.be/RzEtJ8eBYaI)|[![](.imgs/youtube2.png)](https://youtu.be/MvFCOWi6ea4)|
|:----:|:----:|
|[Video demonstration Command Line Interface](https://youtu.be/RzEtJ8eBYaI)| [Video demonstration using an IDE](https://youtu.be/MvFCOWi6ea4)|


### Read the ___JasonEmbedded Whitepaper___
|[![](.imgs/researchGate.jpg)](https://www.researchgate.net/publication/374620450_A_Spin-off_Version_of_Jason_for_IoT_and_Embedded_Multi-Agent_Systems)|[![](.imgs/springer.png)](https://link.springer.com/chapter/10.1007/978-3-031-45368-7_25)|
|:----:|:----:|
| [Available at ResearchGate](https://www.researchgate.net/publication/374620450_A_Spin-off_Version_of_Jason_for_IoT_and_Embedded_Multi-Agent_Systems)|[Available at Springer Nature](https://link.springer.com/chapter/10.1007/978-3-031-45368-7_25)|

## How to install?
You can install the chonIDE in a Debian, Ubuntu or derivates Linux Distributions. In a terminal, execute the steps described below:

```console
echo "deb [trusted=yes] http://packages.chon.group/ chonos main" | sudo tee /etc/apt/sources.list.d/chonos.list
sudo apt update
sudo apt install jason-embedded
```

## How to use?
### Consult the [jasonEmbedded StdLib](jasonEmbedded-StdLib)