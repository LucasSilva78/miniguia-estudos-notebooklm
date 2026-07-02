# Miniguia de Estudos com NotebookLM: Redes de Computadores

Desafio de projeto prático desenvolvido em parceria com a DIO (Digital Innovation One), explorando o uso da Inteligência Artificial como ferramenta de aprendizagem ativa e curadoria de conhecimento.

---

## 🎯 Contexto e Objetivos

### Contexto
O tema escolhido para a criação deste caderno temático foi **Redes de Computadores**. A escolha justifica-se pela relevância atual do assunto no cenário tecnológico e pela necessidade de aprofundamento prático em suas nuances, arquitetura de camadas e diretrizes de infraestrutura.

### Objetivos de Estudo
* Compreender os conceitos fundamentais e a arquitetura básica do modelo OSI e TCP/IP.
* Analisar os principais desafios práticos, equipamentos e protocolos associados à comunicação de dados.
* Criar uma base de conhecimento consolidada e reutilizável para futuras revisões e consultas técnicas.

---

## 📚 Curadoria de Fontes
As fontes abaixo foram criteriosamente selecionadas e submetidas ao NotebookLM para servir de base de dados confiável para a IA:

1. **Cisco Networking Academy - Conceitos Básicos de Rede** — [Acessar Curso](https://www.netacad.com/pt/courses/networking-basics?courseLang=pt-BR)
   * Aborda a base de redes, funcionamento de dispositivos, mídias de transmissão e protocolos.
2. **Professora Nattane (Segurança da Informação)** — [Acessar Canal](https://www.youtube.com/results?search_query=professora+nattane+seguran%C3%A7a+da+informa%C3%A7%C3%A3o)
   * Introdução ao estudo e didática acadêmica aplicada a Redes de Computadores e segurança.
3. **Fundamentos de Redes de Computadores - e-Tec Brasil (IFPR)** — [Acessar PDF](https://ifpr.edu.br/pronatec/wp-content/uploads/sites/46/2012/07/Instalador_e_Reparador_de_Redes_de_Computadores.pdf)
   * Material focado em comunicação de dados, conceitos, classificações geográficas e topologias de redes.

---

## 🧪 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta seção, é documentado o processo de interação com o NotebookLM, demonstrando a evolução das perguntas e as estratégias utilizadas para extrair o melhor da IA.

### 🔍 Variações de Prompts Testados

#### Teste 1: Prompt Inicial (Superficial)
* **Prompt:** *"Crie uma apostila com o conteúdo dos vídeos anexados sobre redes de computadores. Sendo objetivo e de fácil compreensão."*
* **Resultado Obtido:** Uma resposta genérica e resumida demais.
* **Análise/Dificuldade:** A IA não explorou de forma profunda os detalhes técnicos e a infraestrutura presentes nos materiais enviados.

#### Teste 2: Prompt Refinado (Estratégico)
* **Prompt:** *"Transcreva melhor os vídeos criando mais material de estudos, pois quero uma apostila para estudar sobre redes de computadores. Além disso, forneça uma explicação detalhada, mas de linguagem simples, sobre a pilha de protocolos TCP/IP e o Modelo OSI."*
* **Resultado Obtido:** Resposta rica, detalhada, estruturada por camadas e estritamente baseada nas fontes fornecidas.
* **Por que funcionou:** A especificação dos modelos desejados (OSI e TCP/IP) e o direcionamento de escopo forçaram a IA a cruzar os dados dos PDFs e dos vídeos de forma analítica.

### 🩹 Cicatrizes e Soluções (Troubleshooting)
* **Problema:** Inicialmente, a IA gerou pouco material de estudo, sintetizando de forma muito rasa temas complexos de redes.
* **Solução:** Expandi o contexto alimentando o NotebookLM com PDFs adicionais e anotações de texto extraídas diretamente do curso da Cisco Networking Academy. Refinar as instruções pedindo comparações detalhadas eliminou as respostas vagas.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📝 Resumo Estruturado do Assunto

#### Introdução às Redes
Uma rede de computadores é formada por dois ou mais dispositivos (*hosts*) interconectados com o objetivo de trocar informações e compartilhar recursos. Esses recursos podem ser físicos (como impressoras) ou lógicos (como arquivos e serviços de streaming). A comunicação é regida por protocolos, que funcionam como um conjunto de regras para que dispositivos de fabricantes diferentes se entendam. O modelo predominante é a arquitetura **cliente-servidor**, onde o cliente faz requisições e o servidor fornece o serviço solicitado.

#### Arquitetura e Modelos de Camadas
Para gerenciar a complexidade da comunicação, utilizam-se modelos em camadas:
* **Modelo OSI:** Um guia teórico composto por 7 camadas (Física, Enlace, Rede, Transporte, Sessão, Apresentação e Aplicação).
* **Modelo TCP/IP:** O padrão prático e real da Internet, estruturado em 4 ou 5 camadas.

A comunicação ocorre através do **encapsulamento**: ao enviar um dado, ele desce as camadas recebendo cabeçalhos (*headers*) com informações específicas (como portas e IPs); no destino, ocorre o **desencapsulamento** à medida que o dado sobe as camadas até a aplicação.

As redes são classificadas pela sua abrangência geográfica:
* **PAN (Personal Area Network):** Rede pessoal (ex: Bluetooth).
* **LAN (Local Area Network):** Rede local (casas ou escritórios).
* **MAN (Metropolitan Area Network):** Rede metropolitana (cidade ou campus universitário).
* **WAN (Wide Area Network):** Rede de longa distância (países ou continentes).

#### Boas Práticas e Equipamentos
A evolução tecnológica substituiu dispositivos "não inteligentes" como o **Hub** (que apenas replica o sinal elétrico para todas as portas, gerando colisões) pelo **Switch**. O Switch opera na Camada 2 (Enlace), lê o Endereço MAC de destino e envia os dados apenas para a porta correta, isolando os domínios de colisão.

Outras práticas fundamentais envolvem:
* **Cabeamento Estruturado:** Organização física baseada em normas (como a NBR 14565) para garantir escalabilidade e manutenção ágil.
* **Uso de Roteadores:** Dispositivos de Camada 3 (Rede) essenciais para interconectar redes distintas, gerenciar domínios de *broadcast* e encaminhar pacotes usando o Endereço IP.
* **Métricas de Desempenho:** Avaliação constante da Largura de Banda (capacidade teórica), *Throughput* (taxa real de transferência de dados) e Latência (atraso no tráfego).

### 📕 Glossário de Conceitos Aprendidos

* **Protocolo:** Um conjunto definido de regras ou padrões que os computadores devem seguir para estabelecer comunicação na rede.
* **Endereço MAC:** Endereço físico, permanente e exclusivo gravado na placa de rede (NIC) de cada dispositivo. Composto por 48 bits expressos em notação hexadecimal.
* **Endereço IP:** Endereço lógico que identifica um host na rede. O padrão IPv4 possui 32 bits divididos em quatro octetos decimais.
* **Máscara de Rede:** Máscara binária que define qual porção do endereço IP pertence à identificação da rede e qual pertence aos hosts.
* **Encapsulamento:** Processo de empacotamento de dados, adicionando cabeçalhos de controle específicos à medida que a informação desce pelas camadas da rede.
* **Gateway:** Dispositivo que atua como ponto de saída de uma rede local em direção a redes externas ou à Internet (geralmente desempenhado pelo roteador).
* **ARP (Address Resolution Protocol):** Protocolo responsável por mapear um endereço lógico IP conhecido em seu respectivo endereço físico MAC na rede local.
* **NAT (Network Address Translation):** Mecanismo que permite traduzir endereços de IP privados de uma rede local em um único (ou poucos) IP público para navegação na Internet.
* **CRC (Cyclic Redundancy Check):** Código de detecção de erros anexado ao final do quadro na Camada de Enlace para verificar a integridade dos bits recebidos.
* **CSMA/CD (Carrier Sense Multiple Access with Collision Detection):** Protocolo de acesso ao meio que faz com que o dispositivo verifique se o canal está livre antes de transmitir e interrompa a transmissão caso detecte uma colisão de dados (comum em redes Ethernet compartilhadas).

### 🔄 Prompts Reutilizáveis para Revisão

Utilize os comandos abaixo diretamente no seu chat do NotebookLM para realizar revisões ou simular exames no futuro:

* **Para gerar simulados técnicos:** *"Com base nos materiais de Redes de Computadores e na arquitetura Cisco anexados neste caderno, crie 5 perguntas de múltipla escolha focadas no Modelo OSI e TCP/IP, contendo gabarito comentado passo a passo."*
* **Para engenharia reversa de problemas (Troubleshooting):** *"A partir da fonte do e-Tec Brasil, liste os principais problemas físicos que causam perda de pacotes e alta latência em redes locais e como resolvê-los."*
