**Coordenadoria do curso integrado em Eletrônica**

**RELATÓRIO DE ATIVIDADES DE PESQUISA OU EXTENSÃO**

**RETROFIT E MODERNIZAÇÃO DE PLACAR ELETRÔNICO POLIESPORTIVO CONTROLADO VIA WI-FI E MANUTENÇÃO DE SISTEMAS ELETRÔNICOS**

**Aracaju - SE**

**2025**

**Andrey Kauã da Silva Marinho**

**Relatório de Estágio Curricular**

**RETROFIT E MODERNIZAÇÃO DE PLACAR ELETRÔNICO POLIESPORTIVO CONTROLADO VIA WI-FI E MANUTENÇÃO DE SISTEMAS ELETRÔNICOS**

Relatório referente a atividades de pesquisa para equiparação de carga horária de estágio curricular obrigatório apresentado ao curso técnico de Eletrônica do Instituto Federal de Educação Tecnológica de Sergipe, como requisito para obtenção do título de técnico em Eletrônica e certificado de conclusão do ensino médio.

---

**INFORMAÇÕES GERAIS**

**Identificação do Aluno:**

**Nome:** Andrey Kauã da Silva Marinho

**CPF:** 094.017.435-92

**Endereço:** Rua Nova, n.º 500                                                     **Turma:** 3.º IELN

**Bairro:** Rosa Maria                                                          **Curso:** Eletrônica

**CEP:** 49107-042                                                              **Ano de conclusão:** 2025

**Celular:** (79) 98100-8774

**Período do estágio:** 22/04/2025 a 30/08/2025 (13h às 17h – 4h diárias)

**Identificação da Concedente:**

**Instituição:** Instituto Federal de Educação, Ciência e Tecnologia de Sergipe (IFS) – Campus Aracaju. Coordenadoria do Curso de Eletrotécnica / Pavilhão de Eletrônica "Professor Francisco Jansen" (Laboratório de Eletrônica Digital - 29)

**Endereço:** Av. Eng. Gentil Tavares, 1166 – Bairro: Getúlio Vargas – Aracaju/SE

**CNPJ:** 10.728.444/0003-63                                                  **CEP:** 49055-260

**Telefone:** (79) 3711-3222

**Orientador da Pesquisa/Extensão:** Prof. Rômulo Alves de Oliveira

---

**LISTA DE FIGURAS**

Figura 1 - Vista frontal do placar eletrônico poliesportivo

Figura 2 - Arquitetura distribuída do sistema (Mestre-Escravo)

Figura 3 - Esquemático do chaveamento Low-Side (Transistor NPN)

Figura 4 - Placa de display Microzon DIGITO 24 CM (frente e verso)

Figura 5 - Interface Web SPA - Versão Desktop

Figura 6 - Interface Web SPA - Versão Mobile

Figura 7 - Roteador TP-Link TL-WR829N - Rede isolada

Figura 8 - Esquema de alimentação (12V no VIN, 3.3V parasita)

Figura 9 - Placar eletrônico poliesportivo em operação

Figura 10 - Interface Web SPA - Controle de Placar

Figura 11 - Computador Dell OptiPlex 3050 SFF

Figura 12 - Ferro de solda Hikari Plus SC-60

Figura 13 - Estanho Gobix Sn60Pb40

Figura 14 - Fonte de bancada Minipa MPS-3005B

Figura 15 - Alicate amperímetro Minipa ET-3200

---

**LISTA DE TABELAS**

Tabela 1 - Especificações técnicas do sistema

Tabela 2 - Pinagem da ESP32 (Mestre)

Tabela 3 - Pinagem do Arduino Mega 2560 (Cronômetro)

Tabela 4 - Pinagem dos Arduinos Uno - Lado Local

Tabela 5 - Pinagem dos Arduinos Uno - Lado Visitante

Tabela 6 - Dicionário do protocolo textual serial (UART)

Tabela 7 - Rotas HTTP da interface Web

Tabela 8 - Especificações dos displays Microzon

Tabela 9 - Componentes da eletrônica de potência

Tabela 10 - Levantamento de requisitos

Tabela 11 - Cronograma de atividades desenvolvidas

Tabela 12 - Materiais e orçamentos levantados

---

**SUMÁRIO**

**1 INTRODUÇÃO**

**2 INFORMAÇÕES TÉCNICAS**

2.1 Descrição Geral do Placar

2.2 Circuito de Controle e Microcontroladores

2.3 Circuito de Acionamento e Alimentação

2.4 Interface Web e Comunicação

**3 METODOLOGIA DE TRABALHO**

3.1 Procedimentos e Etapas do Projeto

3.2 Ferramentas e Instrumentos Utilizados

**4 ATIVIDADES DESENVOLVIDAS**

4.1 Recuperação e Teste do Placar

4.2 Manutenção de Aparelhos do Laboratório

4.3 Suporte a Projetos e Minicursos

4.4 Orçamento e Levantamento de Peças

**5 COMENTÁRIOS E CONCLUSÕES**

**6 REFERÊNCIAS BIBLIOGRÁFICAS**

**LISTA DE ASSINATURAS**

---

# 1 INTRODUÇÃO

Este relatório foi elaborado como parte dos requisitos para a conclusão do Ensino Médio e a obtenção do diploma de Técnico de Nível Médio Integrado em Eletrônica pelo Instituto Federal de Educação, Ciência e Tecnologia de Sergipe (IFS). O documento registra as experiências e atividades desenvolvidas durante o estágio curricular obrigatório, realizado no período de 22 de abril a 30 de agosto de 2025, com carga horária diária de quatro horas, no turno das 13h às 17h. As atividades foram realizadas nas dependências da Coordenadoria do Curso de Eletrotécnica da instituição, com atuação direta nos laboratórios didáticos, especificamente no Laboratório de Eletrônica Digital (sala 29), no Pavilhão de Eletrônica "Professor Francisco Jansen".

O estágio permitiu a aplicação dos conhecimentos teóricos adquiridos ao longo do curso em situações práticas, aproximando a formação acadêmica das demandas do ambiente profissional. Foram executadas atividades relacionadas à montagem, elaboração, análise, teste e manutenção de circuitos eletrônicos. A realização dessas tarefas proporcionou o aperfeiçoamento das habilidades no manuseio de instrumentos de medição, ferramentas e equipamentos de bancada, além de estimular o raciocínio lógico, a capacidade de identificar e solucionar falhas e o desenvolvimento de uma postura profissional diante das responsabilidades e demandas da área técnica.

O estágio foi desenvolvido com o propósito de proporcionar ao estudante a oportunidade de aplicar, em situações reais, os conhecimentos teóricos e práticos adquiridos ao longo de sua formação acadêmica, permitindo uma melhor compreensão dos conteúdos estudados e de sua aplicação no ambiente profissional. Além disso, a experiência busca familiarizar o estudante com a rotina de trabalho, os procedimentos técnicos e as responsabilidades relacionadas à sua área de atuação, contribuindo para o desenvolvimento de habilidades, autonomia e capacidade de solucionar problemas. Dessa maneira, o estágio representa uma etapa importante na formação profissional, pois possibilita o aprimoramento das competências adquiridas durante o curso e oferece uma preparação mais sólida para os desafios e as exigências do mercado de trabalho, em conformidade com os objetivos educacionais da instituição.

---

# 2 INFORMAÇÕES TÉCNICAS

## 2.1 Descrição Geral do Placar

O projeto consiste em um placar eletrônico poliesportivo desenvolvido com uma arquitetura de processamento distribuído. O painel apresenta módulos independentes para Faltas (Local e Visitante, de 0 a 19), Cronômetro principal (00:00.0), Pontuação (Local e Visitante, 0 a 199), Período/Set (0 a 9), LEDs de Tempo Técnico (T1 a T4) e Sirene automática.

A arquitetura divide a carga computacional de forma inteligente: o Mestre (Master-ESP32) é responsável exclusivo pela camada de rede (Wi-Fi), pela hospedagem do servidor Web, pela interpretação das requisições assíncronas do usuário e pelo roteamento dos comandos textuais via portas seriais (UART). Os Escravos (Slaves - 1 Arduino Mega 2560 e 4 Arduinos Uno) ficam livres de processamento de rede, dedicando 100% dos seus ciclos de clock (16 MHz) para manter a base de tempo do cronômetro com precisão e controlar fisicamente as portas digitais que acionam os displays de potência. A comunicação Mestre-Escravo emprega uma topologia mista: Ligação Direta para o cronômetro (garantindo latência zero) e topologia em Cascata (Daisy Chain) para os placares laterais, otimizando drasticamente o uso de pinos GPIO da ESP32. A **Tabela 1** apresenta as especificações técnicas gerais do sistema.

**Tabela 1** - Especificações técnicas do sistema

| Especificação | Detalhe |
|---|---|
| Cronômetro principal | 5 dígitos (00:00.0), base de tempo 100 ms |
| Pontuação (Local/Visitante) | 0 a 199 (3 dígitos cada) |
| Faltas (Local/Visitante) | 0 a 19 (2 dígitos cada) |
| Período/Set | 0 a 9 (1 dígito) |
| Tempos Técnicos | T1, T2 (Local); T3, T4 (Visitante) - Lógica invertida LOW=aceso |
| Sirene | Automática, 3 segundos ao final da contagem |
| Comunicação Mestre-Escravo | UART 9600 bps, 8N1, 3 barramentos independentes |
| Interface de controle | Web Server HTTP (SPA) via Wi-Fi 2.4 GHz |
| Rede Wi-Fi | Isolada via roteador TP-Link TL-WR829N |
| IP do servidor | 192.168.1.200 (estático) |
| Alimentação displays | 12V DC (ânodo comum) |
| Chaveamento | Low-Side com transistores NPN (BC547/BC250) |

Fonte: Próprio autor, 2025.

A **Figura 1** mostra o placar eletrônico poliesportivo já modernizado e em operação.

**Figura 1** - Vista frontal do placar eletrônico poliesportivo

Fonte: Próprio autor, 2025.

A **Figura 2** apresenta o diagrama de blocos da arquitetura distribuída Mestre-Escravo.

**Figura 2** - Arquitetura distribuída do sistema (Mestre-Escravo)

Fonte: Próprio autor, 2025.

**Tabela 1** - Especificações técnicas do sistema

| Especificação | Detalhe |
|---|---|
| Cronômetro principal | 5 dígitos (00:00.0), base de tempo 100 ms |
| Pontuação (Local/Visitante) | 0 a 199 (3 dígitos cada) |
| Faltas (Local/Visitante) | 0 a 19 (2 dígitos cada) |
| Período/Set | 0 a 9 (1 dígito) |
| Tempos Técnicos | T1, T2 (Local); T3, T4 (Visitante) - Lógica invertida LOW=aceso |
| Sirene | Automática, 3 segundos ao final da contagem |
| Comunicação Mestre-Escravo | UART 9600 bps, 8N1, 3 barramentos independentes |
| Interface de controle | Web Server HTTP (SPA) via Wi-Fi 2.4 GHz |
| Rede Wi-Fi | Isolada via roteador TP-Link TL-WR829N |
| IP do servidor | 192.168.1.200 (estático) |
| Alimentação displays | 12V DC (ânodo comum) |
| Chaveamento | Low-Side com transistores NPN (BC547/BC250) |

Fonte: Próprio autor, 2025.

---

## 2.2 Circuito de Controle e Microcontroladores

### 2.2.1 Lógica de Programação, Servidor HTTP e Isolamento de Rede

O gerenciamento central de rede é executado pela ESP32, operando com endereço IP fixo estático (192.168.1.200) estabelecido via `WiFi.config(...)`. Para garantir estabilidade, segurança e evitar interferências e bloqueios institucionais, a ESP32 não se conecta à rede do IFS (Instituto Federal de Sergipe). Em vez disso, o sistema utiliza um roteador dedicado TP-Link TL-WR829N, criando uma rede local (WLAN) totalmente isolada e exclusiva para o controle do placar.

A biblioteca `WebServer` cria um servidor HTTP na porta 80 que processa as requisições ativamente no `loop()` por meio de `server.handleClient()`. Para evitar o esgotamento da memória RAM (SRAM) da ESP32, toda a marcação HTML, CSS e JavaScript da interface Web é armazenada diretamente na memória Flash utilizando o modificador `PROGMEM` (constante `index_html`).

A arquitetura dispõe de botões independentes de subtração (-) e adição (+) lado a lado para cada função. Ao clicar em um botão, o JavaScript executa uma requisição assíncrona `fetch('/' + command)`, acionando a rota HTTP correspondente na ESP32, que dispara diretamente os comandos via UART com o prefixo `DI_...` (diminuir) ou `AU_...` (aumentar). Esse método Single Page Application (SPA) elimina a necessidade de recarregar a página.

O ajuste do cronômetro é manipulado localmente pela variável `adjustedNumber` do JavaScript. Apenas no momento em que o operador clica em ENVIAR TEMPO PARA TELA (rota `/confirmar`), a ESP32 descarrega a variável numérica na Serial padrão (TX0), aguarda 300 ms de margem de segurança (`delay(300)`) e transmite o gatilho definidor "Crescente\n" ou "Decrescente\n" para iniciar imediatamente a contagem no Arduino Mega.

### 2.2.2 Mapa de Pinagem e Interligação da ESP32 (Controlador Mestre)

A ESP32 gerencia três UARTs de hardware simultaneamente a 9600 bps. A interligação física deve seguir o quadro abaixo rigorosamente.

**A Tabela 2 apresenta a pinagem da ESP32 (Mestre).**

**Tabela 2** - Pinagem da ESP32 (Mestre)

| Função Lógica | Pino da ESP32 | Cabeamento / Destino de Conexão |
|---|---|---|
| UART 0 (TX0) | GPIO 1 | Cabo direto para o pino RX0 (Pino 0) do Arduino Mega 2560 (Cronômetro) |
| UART 1 (TX1) | GPIO 22 | Cabo de cascata 1 para o pino RX (Pino 0) do Arduino Uno (Nó 1 Local) |
| UART 1 (RX1) | GPIO 23 | Inicializado no software, mas não conectado fisicamente (unidirecional) |
| UART 2 (TX2) | GPIO 19 | Cabo de cascata 2 para o pino RX (Pino 0) do Arduino Uno (Nó 1 Visitante) |
| UART 2 (RX2) | GPIO 21 | Inicializado no software, mas não conectado fisicamente (unidirecional) |
| Alimentação | Pino 3.3V | Recebe energia (3.3V) diretamente do pino 3.3V do Arduino Uno do Set (Node_Visitante_Controlador) |
| Aterramento | GND | Malha de Terra Comum |

Fonte: Próprio autor, 2025.

---

## 2.3 Lógica e Programação dos Módulos Escravos (Arduinos)

O cálculo base de tempo assenta numa engenharia matemática rigorosa baseada em módulo (%) e divisão (/) de inteiros, extraindo as unidades a cada 100 ms para não bloquear o processador com `delay()` longos:

- Milissegundos (0-9): `tempo_ms % 10`
- Unidade Segundo (0-9): `(tempo_ms / 10) % 10`
- Dezena Segundo (0-5): `(tempo_ms / 100) % 6`
- Unidade Minuto (0-9): `(tempo_ms / 600) % 10`
- Dezena Minuto (0-9): `(tempo_ms / 6000) % 10`

O Arduino Mega requer o mapeamento de 35 pinos GPIO para cobrir todos os segmentos dos 5 displays, além da sirene e comunicação. As **Tabelas 3, 4 e 5** detalham a pinagem completa dos módulos escravos.

**Tabela 3** - Pinagem do Arduino Mega 2560 (Cronômetro)

| Componente | Seg A | Seg B | Seg C | Seg D | Seg E | Seg F | Seg G |
|---|---|---|---|---|---|---|---|
| Display 1 (Décimos 0.x) | 52 | 50 | 40 | 48 | 38 | 42 | 44 |
| Display 2 (Unidade Seg x0:0x.0) | 8 | 9 | 2 | 3 | 4 | 5 | 6 |
| Display 3 (Dezena Seg 00:X0.0) | A11 | A10 | 32 | 46 | 30 | 36 | 34 |
| Display 4 (Unidade Min 0X:00.0) | A7 | A6 | A13 | A12 | A15 | A5 | A4 |
| Display 5 (Dezena Min X0:00.0) | A3 | A2 | A9 | A8 | A14 | A0 | A1 |
| Sirene/Buzzer | Pino 45 (HIGH por 3s ao fim) | | | | | | |
| UART0 RX | Pino 0 (← ESP32 TX0) | | | | | | |

Fonte: Próprio autor, 2025.

**Tabela 4** - Pinagem dos Arduinos Uno - Lado Local

| Arduino Uno | Função Física do Display / Saída | Pinos dos Segmentos (A a G) | Pino Especial / Auxiliar |
|---|---|---|---|
| Node_Local_Controlador (Nó 1) | Faltas Locais (0-19) | 2, 3, 4, 5, 6, 7, 8 | A0 (acende dezena de faltas ≥10) |
|  | LEDs de Tempo Técnico T1,T2 | 9, 10 (T1), 11, 12 (T2) | LOW = aceso (invertido) |
|  | Relay Pontuação → Nó 2 | TX (Pino 1) → RX do Nó 2 | `Serial.println()` |
|  | Recepção ESP32 | RX (Pino 0) ← ESP32 TX1 (GPIO22) | `Serial.readStringUntil('\n')` |
| Node_Local_Display (Nó 2) | Dezena de Pontos Locais | 2, 3, 4, 5, 6, 8, 7 |  |
|  | Unidade de Pontos Locais | 9, 10, 11, 12, 13, A5, A4 | A0 (acende centena ≥100) |
|  | Recepção Nó 1 | RX (Pino 0) ← TX do Nó 1 | `Serial.readStringUntil('\n')` |

Fonte: Próprio autor, 2025.

**Tabela 5** - Pinagem dos Arduinos Uno - Lado Visitante

| Arduino Uno | Função Física do Display / Saída | Pinos dos Segmentos (A a G) | Pino Especial / Auxiliar |
|---|---|---|---|
| Node_Visitante_Controlador (Nó 1) | Faltas Visitantes (0-19) | 2, 3, 4, 5, 6, 8, 7 | A0 (acende dezena de faltas ≥10) |
|  | Período / Set (0-9) | 9, 10, 11, 12, 13, A5, A4 |  |
|  | Relay Pontuação → Nó 2 | TX (Pino 1) → RX do Nó 2 | `Serial.println()` |
|  | Recepção ESP32 | RX (Pino 0) ← ESP32 TX2 (GPIO19) | `Serial.readStringUntil('\n')` |
|  | Alimentação ESP32 | Pino 3.3V → ESP32 3.3V | Parasita |
| Node_Visitante_Display (Nó 2) | Dezena de Pontos Visitantes | 2, 3, 4, 5, 6, 8, 7 |  |
|  | Unidade de Pontos Visitantes | 9, 10, 11, 12, 13, A5, A4 |  |
|  | Recepção Nó 1 | RX (Pino 0) ← TX do Nó 1 | `Serial.readStringUntil('\n')` |

Fonte: Próprio autor, 2025.

---

## 2.3 Circuito de Acionamento e Alimentação

### 2.3.1 Análise do Esquema Elétrico das Placas Microzon DIGITO 24 CM

A visibilidade é garantida por displays de fenolite cobreada. Com base no diagrama elétrico de engenharia fornecido na bancada de testes, a anatomia interna de chaveamento de 12V de cada segmento do painel opera da seguinte forma:

A malha de potência (Linha de Base, +12V) tem a tensão de 12V DC da fonte de potência entrando pela parte inferior do circuito e distribuindo-se ativamente para as submalhas de LEDs do segmento. A associação série-paralelo divide o segmento numérico em 3 ramos paralelos para distribuir e dissipar a carga de forma homogênea. Cada um destes três ramos é composto rigorosamente por 4 LEDs vermelhos de alto brilho montados em série.

Para proteger as junções P-N dos LEDs contra fuga térmica, cada um dos 3 ramos em série conta com o seu próprio resistor limitador de corrente de 180 Ω (posicionados logo no topo de cada ramo). Após passar pela série de 4 LEDs e pelo respectivo resistor de 180 Ω em cada ramo, a corrente total das três malhas converge para um barramento superior único. Este barramento conecta-se diretamente ao pino Coletor de um transistor NPN.

### 2.3.2 O Desafio Eletrônico e o Chaveamento Low-Side (GND)

O grande divisor entre microcontroladores de 5V lógicos (Arduinos) e equipamentos de potência de 12V é o acoplamento elétrico isolado. A solução adotada é a topologia de Emissor Comum (Low-Side Switch):

1. **Estado Cortado (Nível Lógico 0V)**: Quando o Arduino envia LOW, a base do transistor fica desenergizada. O circuito de 12V permanece aberto e os LEDs ficam apagados.
2. **Estado Saturado (Nível Lógico 'H' - 5V)**: O pino digital do microcontrolador (indicado por 'H') injeta 5V. Essa tensão atravessa imediatamente o resistor de atenuação de 330 Ω conectado à Base do transistor.
3. **Física da Saturação**: O transistor NPN tem o seu Emissor conectado solidamente ao Terra (GND). O sinal vindo de 'H' satura a Base do componente de forma profunda, transformando a junção Coletor-Emissor num "curto-circuito" controlado. A carga de 12V (dos 3 ramos de LEDs) é violentamente escoada para o GND, fechando o circuito e acendendo os 12 LEDs instantaneamente.

O pino 45 do Mega, responsável pela Sirene/Buzzer, emprega o exato mesmo princípio de chaveamento Low-Side para fechar o pólo da bobina de um relé ou sirene 12V.

**A Figura 3 ilustra o esquemático do chaveamento Low-Side.**

**Figura 3** - Esquemático do chaveamento Low-Side (Transistor NPN)

Fonte: Próprio autor, 2025.

### 2.3.3 Topologia de Alimentação Lógica (12V no VIN e 3.3V para ESP32)

A distribuição de energia lógica do sistema foi projetada de forma robusta, aproveitando os reguladores de tensão integrados nas próprias placas, o que dispensou o uso de conversores rebaixadores (buck converters) externos.

- **Alimentação dos Arduinos (12V direto no pino VIN)**: A tensão primária de 12V DC proveniente da fonte de potência é puxada e inserida simultaneamente em cada pino VIN do Arduino Mega 2560 e de todos os quatro Arduinos Uno. Os reguladores lineares internos das placas convertem autonomamente esses 12V para os 5V necessários para operar a lógica do chip ATmega e garantir o nível digital 'H' que satura as bases dos transistores.
- **Alimentação do Mestre ESP32 (3.3V via Arduino do Set)**: Como a ESP32 opera estritamente em 3.3V (sendo 5V letal para seus pinos dependendo da board), a sua alimentação foi extraída de forma engenhosa de um módulo escravo. O pino de alimentação da ESP32 é conectado diretamente através de um cabo ao pino 3.3V do Arduino Uno responsável pelo Set (Node_Visitante_Controlador).

### 2.3.4 A Regra de Ouro: O Referencial Comum (GND Geral)

Toda esta arquitetura eletrônica (incluindo o roteamento de energia parasita da seção anterior) falhará catastroficamente se a lei do GND unificado não for respeitada na fiação do chassi:

- A fonte de potência de 12V (que alimenta as placas Microzon) e o barramento terra dos microcontroladores devem ter seus fios negativos (pretos) soldados juntos.
- Se não houver GND comum, a corrente proveniente de "H" (5V) que entra na Base do transistor (via resistor de 330 Ω) não terá como retornar para a placa do Arduino pelo pino do Emissor. O transistor não vai saturar e o display não acenderá.
- A corrente que alimenta a ESP32 também precisa desse caminho de retorno para fechar o circuito com o Arduino do Set. Além disso, a comunicação UART TX/RX perderá o referencial de zero volt, paralisando a leitura de dados no placar inteiro.

**A Figura 3 ilustra o esquemático do chaveamento Low-Side.**

**Figura 3** - Esquemático do chaveamento Low-Side (Transistor NPN)

Fonte: Próprio autor, 2025.

**A Figura 4 mostra as placas de display Microzon (frente e verso).**

**Figura 4** - Placa de display Microzon DIGITO 24 CM (frente e verso)

Fonte: Próprio autor, 2025.

**Figura 7** - Esquema de alimentação (12V no VIN, 3.3V parasita)

Fonte: Próprio autor, 2025.

**Figura 8** - Roteador TP-Link TL-WR829N - Rede isolada

Fonte: TP-Link. Acesso em: 15/01/2026.

---

## 2.4 Interface Web e Comunicação

### 2.4.1 Protocolo UART

Todo o tráfego utiliza 9600 bps, e a string termina obrigatoriamente em `\n` (Line Feed), vital para a detecção da string via `readStringUntil('\n')` nos módulos escravos.

**Tabela 6** - Dicionário do protocolo textual serial (UART)

| Comando / String | Destino | Ação Lógica Pura no Sistema |
|---|---|---|
| AU_PONT_LO / DI_PONT_LO | Serial1 (Nó 1 Local) | Adiciona/Subtrai a pontuação do Time A (0-199). O pino A0 liga se ≥100. |
| AU_FAL_LO / DI_FAL_LO | Serial1 (Nó 1 Local) | Adiciona/Subtrai as faltas do Time A (0-19). O pino A0 liga se ≥10. |
| AU_PONT_VI / DI_PONT_VI | Serial2 (Nó 1 Visitante) | Adiciona/Subtrai a pontuação do Time B (0-199). O pino A0 liga se ≥100. |
| AU_FAL_VI / DI_FAL_VI | Serial2 (Nó 1 Visitante) | Adiciona/Subtrai as faltas do Time B (0-19). |
| AU_SET / DI_SET | Serial2 (Nó 1 Visitante) | Adiciona/Subtrai os Períodos / Sets (0 a 9) exibidos no Display 2 do visitante. |
| AU_LOCA / DI_LOCA | Serial1 (Nó 1 Local) | Controla o Tempo Técnico do Time A. A lógica física dos pinos T1/T2 é invertida: LOW acende. |
| AU_VISI / DI_VISI | Serial1 (Nó 1 Local) | Controla o Tempo Técnico do Time B, acionando os pinos T3/T4 em LOW. |
| [minutos] | Serial (Arduino Mega) | Carga do tempo. Variável despachada via TX0 antes do start do cronômetro. |
| Crescente / Decrescente | Serial (Arduino Mega) | Define a flag lógica tipo progressivo/regressivo e libera o loop do relógio. |
| PAUSAR | Serial (Arduino Mega) | Inverte o bit lógico paused = !paused, travando ou soltando o timer de 100ms. |
| RESETAR | Transmissão Global (Serial1/2/Serial) | Reinicializa variáveis em todos os Arduinos. Apaga displays e sirene. |

Fonte: Próprio autor, 2025.

### 2.4.2 Interface Web SPA e Rede Wi-Fi Isolada

A interface de controle do usuário foi desenvolvida como uma Single Page Application embarcada no próprio microcontrolador. Todo o código HTML, CSS e JavaScript da interface Web é armazenado na memória Flash da ESP32 com o uso da diretiva `PROGMEM`, economizando memória RAM. A interface dispõe de botões dedicados de adição e subtração que utilizam requisições assíncronas (`fetch API`) para enviar os comandos diretamente às rotas HTTP da ESP32, proporcionando atualização em tempo real sem a necessidade de recarregar a página web.

**Tabela 7** - Rotas HTTP da interface Web

| Rota HTTP | Comando UART Enviado | Função |
|---|---|---|
| /local_pontuacao | AU_PONT_LO | Incrementa pontuação Local |
| /local_pontuacao_menos | DI_PONT_LO | Decrementa pontuação Local |
| /local_falta | AU_FAL_LO | Incrementa faltas Local |
| /local_falta_menos | DI_FAL_LO | Decrementa faltas Local |
| /local_tempo | AU_LOCA | Incrementa Tempo Técnico Local |
| /local_tempo_menos | DI_LOCA | Decrementa Tempo Técnico Local |
| /visitante_pontuacao | AU_PONT_VI | Incrementa pontuação Visitante |
| /visitante_pontuacao_menos | DI_PONT_VI | Decrementa pontuação Visitante |
| /visitante_falta | AU_FAL_VI | Incrementa faltas Visitante |
| /visitante_falta_menos | DI_FAL_VI | Decrementa faltas Visitante |
| /visitante_tempo | AU_VISI | Incrementa Tempo Técnico Visitante |
| /visitante_tempo_menos | DI_VISI | Decrementa Tempo Técnico Visitante |
| /set | AU_SET | Incrementa Set/Período |
| /set_menos | DI_SET | Decrementa Set/Período |
| /crescente | Crescente / Decrescente | Alterna direção do cronômetro |
| /confirmar | [valor] + delay(300) + Crescente/Decrescente | Envia tempo e inicia cronômetro |
| /pausar | PAUSAR | Pausa/retoma cronômetro |
| /resetar | RESETAR (todas UARTs) | Reset global do sistema |
| /numero_X (0-100) | Armazena em adjustedNumber | Define minutos do cronômetro |

Fonte: Próprio autor, 2025.

**Tabela 8** - Especificações dos displays Microzon

| Parâmetro | Valor |
|---|---|
| Modelo | DIGITO 24 CM |
| Material | Fenolite face simples |
| Tensão de operação | 12V DC (ânodo comum) |
| LEDs por segmento | 12 (3 ramos × 4 série) |
| Resistor limitador por ramo | 180 Ω |
| Corrente por ramo | ~17.8 mA |
| Corrente total por segmento | ~53 mA |
| Transistor chaveamento | NPN (BC547/BC250) |
| Resistor de base | 330 Ω |

Fonte: Próprio autor, 2025.

**Tabela 9** - Componentes da eletrônica de potência

| Componente | Quantidade | Especificação |
|---|---|---|
| Transistores NPN | 63 (7 seg × 9 displays) + 1 (sirene) | BC547 ou BC250 |
| Resistores base 330Ω | 64 | 1/4 W, 5% |
| Resistores limitador 180Ω | 189 (3 por segmento × 63) | 1/4 W, 5% |
| LEDs vermelhos alto brilho | 756 (12 por segmento × 63) | Vf ≈ 2.2V |
| Diodo flyback (sirene) | 1 | 1N4007 |

Fonte: Próprio autor, 2025.

### 2.4.2 Interface Web SPA e Rede Wi-Fi Isolada

A interface de controle do usuário foi desenvolvida como uma Single Page Application embarcada no próprio microcontrolador. Todo o código HTML, CSS e JavaScript da interface Web é armazenado na memória Flash da ESP32 com o uso da diretiva `PROGMEM`, economizando memória RAM. A interface dispõe de botões dedicados de adição e subtração que utilizam requisições assíncronas (`fetch API`) para enviar os comandos diretamente às rotas HTTP da ESP32, proporcionando atualização em tempo real sem a necessidade de recarregar a página web.

A rede Wi-Fi isolada foi fisicamente estabelecida pelo roteador TP-Link TL-WR829N. Isso bloqueia a comunicação da ESP32 com a rede corporativa do IFS, garantindo estabilidade e evitando bloqueios de portas. A ESP32 opera com IP fixo 192.168.1.200.

**A Figura 5 ilustra a interface Web SPA na versão desktop.**

**Figura 5** - Interface Web SPA - Versão Desktop

Fonte: Próprio autor, 2025.

**A Figura 6 apresenta a versão mobile da interface.**

**Figura 6** - Interface Web SPA - Versão Mobile

Fonte: Próprio autor, 2025.

**A Figura 7 apresenta o esquema de alimentação do sistema.**

**Figura 7** - Esquema de alimentação (12V no VIN, 3.3V parasita)

Fonte: Próprio autor, 2025.

**A Figura 8 mostra o roteador TP-Link TL-WR829N utilizado para a rede isolada.**

**Figura 8** - Roteador TP-Link TL-WR829N - Rede isolada

Fonte: TP-Link. Acesso em: 15/01/2026.

---

# 3 METODOLOGIA DE TRABALHO

## 3.1 Procedimentos e Etapas do Projeto

### 3.1.1 Levantamento de Requisitos e Análise do Equipamento Original

Durante o estágio, foram adotadas metodologias voltadas à identificação e resolução de problemas, à manutenção de equipamentos e ao desenvolvimento de projetos na área de eletrônica. As atividades envolveram diferentes procedimentos práticos, de acordo com as necessidades de cada trabalho, abrangendo desde a análise das condições de funcionamento de equipamentos e circuitos até a elaboração, execução e implementação de soluções.

Para isso, eram avaliados os recursos disponíveis, identificados os materiais necessários e definidos os procedimentos mais adequados para cada situação. Uma das principais frentes de trabalho esteve relacionada à manutenção e ao reparo de equipamentos eletrônicos. Essas atividades envolviam a análise inicial do equipamento, a compreensão de seu funcionamento e a identificação de possíveis falhas, seguida da realização dos procedimentos necessários para sua recuperação.

A **Tabela 10** apresenta o levantamento de requisitos funcionais e não-funcionais definidos para o projeto do placar.

**Tabela 10** - Levantamento de requisitos

| ID | Requisito | Tipo | Prioridade |
|---|---|---|---|
| R01 | Cronômetro 5 dígitos (00:00.0) com base 100 ms | Funcional | Alta |
| R02 | Pontuação Local/Visitante 0-199 | Funcional | Alta |
| R03 | Faltas Local/Visitante 0-19 | Funcional | Alta |
| R04 | Período/Set 0-9 | Funcional | Alta |
| R05 | Tempos Técnicos T1-T4 (2 por time) | Funcional | Alta |
| R06 | Sirene automática 3s ao final | Funcional | Alta |
| R07 | Controle remoto via Wi-Fi (Web) | Funcional | Alta |
| R08 | Botões dedicados + e - por função | Usabilidade | Alta |
| R09 | Rede Wi-Fi isolada e estável | Não-funcional | Alta |
| R10 | IP fixo conhecido (192.168.1.200) | Não-funcional | Média |
| R11 | Interface responsiva (mobile/desktop) | Usabilidade | Média |
| R12 | Reset global de todas as funções | Funcional | Alta |
| R13 | Pausa/Retomada do cronômetro | Funcional | Alta |

Fonte: Próprio autor, 2025.

### 3.1.2 Projeto de Arquitetura Distribuída

A arquitetura foi definida em etapas iterativas: definição de módulos funcionais (6 grupos independentes), atribuição de MCUs (1 ESP32 para rede + roteamento, 1 Mega para cronômetro + 35 GPIOs, 4 Unos em pares Controlador+Display), definição de comunicação (3 UARTs da ESP32: Serial0→Mega, Serial1→Local, Serial2→Visitante, com cascata nos lados), protocolo textual (comandos ASCII terminados em `\n`), alimentação (12V no VIN de todos os Arduinos, ESP32 parasita do 3.3V do Uno do Set, GND comum obrigatório), e interface Web (SPA em PROGMEM, rotas HTTP mapeadas 1:1 para comandos UART).

### 3.1.3 Desenvolvimento de Hardware e Eletrônica de Potência

As etapas incluíram: engenharia reversa do placar original (abertura, identificação de placas Microzon, mapeamento de segmentos, transistores, resistores); recuperação das placas de potência (substituição de transistores BC547/BC250 queimados, ressoldagem de trilhas, verificação de resistores de 180Ω e 330Ω); montagem de protoboard para validação do chaveamento Low-Side com 1 segmento; fiação final no chassi (35 fios Mega→displays, 2×14 fios Unos→displays, 3 cabos UART ESP32→Mega/Unos, alimentação 12V/GND comum); instalação do roteador TP-Link em local protegido.

### 3.1.4 Desenvolvimento de Firmware (6 Microcontroladores)

Ferramentas utilizadas: Arduino IDE 2.x, Visual Studio Code, Wokwi, Tinkercad, Falstad para simulação. A metodologia por módulo foi:

- **Master_ESP32_Server**: desenvolvimento do HTML/CSS/JS em arquivo separado → minificação → embedding em PROGMEM → implementação das rotas HTTP → mapeamento 1:1 rota→comando UART → testes de conectividade Wi-Fi.
- **Modulo_Cronometro_Principal**: algoritmo de base de tempo por aritmética inteira (módulo/divisão) sem `delay()` bloqueante → mapeamento de 35 GPIOs → máquina de estados (parado/crescente/decrescente/pausado) → tratamento de comandos RESETAR, PAUSAR, carga de tempo, gatilho Crescente/Decrescente.
- **Nós Controladores (Local/Visitante)**: recepção UART → parsing de string `readStringUntil('\n')` → lógica de contadores com limites (0-19 faltas, 0-9 set, 0-1 tempo técnico) → acionamento de segmentos próprios → relay (repassar AU_PONT_LO/DI_PONT_LO e AU_PONT_VI/DI_PONT_VI via `Serial.println()` para Nó 2 Display).
- **Nós Display (Local/Visitante)**: recepção UART → parsing → contadores 0-199 → exibição em 2 displays (dezena+unidade ou centena+dezena/unidade) → LED indicador de centena (A0) aceso se ≥100.

Ciclo: Simulação (Wokwi) → Protoboard → Integração no chassi → Testes integrados.

### 3.1.4 Integração, Testes de Bancada e Validação em Campo

As fases de teste seguiram: unitário (cada MCU sozinho com serial monitor), pares (Controlador+Display com ESP32 simulada), cronômetro (ESP32 simulada → Mega), integração completa (todos MCUs + Wi-Fi + Web), e campo (partida simulada 30 min). Os critérios de aceite incluíram: comandos UART produzem saída esperada, cascata funciona, contagem precisa, sirene 3s, pausa/reset funcionam, interface Web controla tudo em tempo real, estabilidade Wi-Fi, sem travamentos, precisão do cronômetro.

---

## 3.2 Ferramentas e Instrumentos Utilizados

Foram utilizadas as seguintes ferramentas computacionais e plataformas de simulação: Arduino IDE para desenvolvimento e upload de firmware; Visual Studio Code para edição de código HTML/CSS/JS da interface Web; Wokwi para simulação de circuitos com ESP32 e Arduinos; Tinkercad Circuits para simulação de circuitos eletrônicos básicos; Falstad Circuit Simulator para análise de circuitos analógicos (chaveamento de transistores); Proteus Design Suite para simulação de circuitos completos. Esses recursos auxiliaram na elaboração, simulação e análise de circuitos eletrônicos, bem como na consulta de conteúdos necessários à execução das tarefas propostas.

Para o desenvolvimento, programação e manutenção do sistema, foi utilizado um computador do modelo Dell OptiPlex 3050 SFF (**Figura 11**), equipado com processador compatível com as demandas de desenvolvimento, 8 GB de memória RAM e unidade de armazenamento do tipo SSD com capacidade de 512 GB. O equipamento foi utilizado em conjunto com monitor, teclado e mouse.

**Figura 11** - Dell OptiPlex 3050 SFF

Fonte: próprio autor, 2025.

As atividades de montagem, adaptação e manutenção dos circuitos eletrônicos foram realizadas com o auxílio de ferramentas específicas para soldagem. Foi utilizado um ferro de solda modelo SC-60 (**Figura 12**), da marca Hikari, com potência nominal de 50 W, adequado para trabalhos em eletrônica de baixa e média potência. Como material de soldagem, utilizou-se estanho em carretel de 250 g, da marca Gobix (**Figura 13**).

**Figura 12** - Hikari Plus SC-60

Fonte: Hikari Ferramentas. Acesso em: 15/01/2026.

**Figura 13** - Gobix Sn60Pb40

Fonte: Cobix. Acesso em: 15/01/2026.

Durante os testes e validações do sistema, também foi utilizada uma fonte de alimentação de bancada, modelo Minipa MPS-3005B (**Figura 14**), com tensão ajustável até 30 V e corrente máxima de 5 A, equipada com display digital de quatro dígitos. Esse equipamento foi fundamental para a realização de testes controlados e seguros dos módulos eletrônicos.

**Figura 13** - Fonte de bancada Minipa MPS-3005B

Fonte: Minipa. Acesso em: 15/01/2026.

Além disso, foi utilizado o alicate amperímetro ET-3200 (**Figura 14**), empregado como apoio nos testes, medições e validações práticas dos circuitos eletrônicos, auxiliando na análise do comportamento dos componentes e no processo de aprendizagem aplicado ao desenvolvimento do projeto.

**Figura 14** - Minipa ET-3200

Fonte: Minipa. Acesso em: 15/01/2026.

---

# 4 ATIVIDADES DESENVOLVIDAS

## 4.1 Recuperação e Teste do Placar

### 4.1.1 Análise e Reparo da Eletrônica de Potência Original

Uma das principais atividades desenvolvidas durante o estágio foi a recuperação de um placar eletrônico poliesportivo que se encontrava sem utilização havia mais de 13 anos. O trabalho tinha como objetivo restabelecer seu funcionamento e, posteriormente, implementar um novo sistema de controle que permitisse sua operação remotamente por meio de uma interface Web.

O trabalho teve início com a abertura do placar e a análise de sua estrutura interna, buscando compreender a organização dos componentes, as conexões elétricas e o funcionamento do sistema original. Essa etapa foi necessária para identificar os principais elementos responsáveis pelo controle e pela exibição das informações, além de verificar as condições gerais de conservação do equipamento.

Após a inspeção inicial, foram realizados reparos nos defeitos aparentes encontrados. Em seguida, foram conduzidos testes para identificar quais partes do sistema ainda apresentavam funcionamento adequado e quais necessitavam de intervenção. Essa verificação permitiu compreender melhor as condições reais do equipamento e estabelecer quais elementos poderiam ser aproveitados na recuperação e quais precisariam ser substituídos ou adaptados.

**A Figura 9 mostra o placar poliesportivo em operação após a modernização.**

**Figura 9** - Placar eletrônico poliesportivo em operação

Fonte: Próprio autor, 2025.

### 4.1.2 Prototipagem e Desenvolvimento do Novo Sistema de Controle

Após a avaliação do equipamento, iniciou-se o desenvolvimento de uma nova solução para seu sistema de controle. Além de recuperar as funcionalidades originais, foi estabelecido como objetivo acrescentar a possibilidade de operação remota por meio de um site, permitindo que os comandos do placar fossem enviados sem a necessidade de acionamento direto em seus circuitos internos.

Para isso, foi necessário desenvolver e testar diferentes circuitos de controle, utilizando componentes eletrônicos e placas de desenvolvimento baseadas em microcontroladores, como Arduino Uno, Arduino Mega e ESP32. A escolha e a utilização desses dispositivos ocorreram de acordo com as necessidades de processamento, controle e comunicação de cada parte do sistema.

Durante essa etapa, foram utilizadas diferentes plataformas computacionais, como Tinkercad, Falstad, Wokwi e Proteus, para a elaboração e simulação dos circuitos. Para o desenvolvimento e a edição dos códigos, foram empregados programas como Arduino IDE e Visual Studio Code (VS Code). Cada ferramenta foi utilizada conforme suas funcionalidades e sua adequação às diferentes necessidades encontradas durante o desenvolvimento.

As simulações permitiram avaliar as ligações, observar o comportamento dos circuitos e realizar alterações antes da montagem física. Dessa maneira, foi possível experimentar diferentes configurações e identificar problemas ainda na etapa de prototipagem, reduzindo a necessidade de modificações diretamente no equipamento.

**A Figura 10 apresenta a interface Web SPA utilizada para controle do placar durante os testes.**

**Figura 10** - Interface Web SPA - Controle de Placar

Fonte: Próprio autor, 2025.

### 4.1.3 Testes Práticos e Implementação

Após o desenvolvimento e a simulação dos circuitos, foram iniciados os testes práticos em bancada, utilizando as placas de desenvolvimento e os componentes eletrônicos selecionados. Nessa etapa, os circuitos simulados eram montados fisicamente para verificar se apresentavam o comportamento esperado. Durante os testes, foram identificados erros de ligação, problemas de programação e necessidades de ajustes, que eram corrigidos conforme os resultados observados.

Com o aprimoramento dos circuitos e a validação de seu funcionamento, foi realizada a implementação do novo sistema de controle no placar físico. Essa etapa envolveu a instalação e a interligação dos módulos eletrônicos, além da integração com o site desenvolvido para o envio remoto dos comandos. O sistema final passou a utilizar uma estrutura composta por diferentes microcontroladores, distribuindo as funções de controle entre os módulos eletrônicos. O ESP32 ficou responsável pela comunicação sem fio e pela interface Web, enquanto as placas Arduino executavam funções específicas relacionadas ao controle dos displays e indicadores do placar.

Após a implementação, foram realizados testes práticos no próprio equipamento, verificando a comunicação entre os módulos e a resposta do placar aos comandos enviados pela interface. Essa etapa permitiu avaliar o funcionamento conjunto dos circuitos, dos microcontroladores e do sistema de controle remoto.

**Tabela 11** - Cronograma de atividades desenvolvidas

| Período | Atividade |
|---|---|
| 22/04 a 02/05/2025 | Análise do equipamento original, abertura do placar, mapeamento interno |
| 05/05 a 16/05/2025 | Reparos na eletrônica de potência, substituição de transistores, ressoldagem |
| 19/05 a 30/05/2025 | Projeto da arquitetura distribuída, definição de pinagem e protocolo UART |
| 02/06 a 20/06/2025 | Desenvolvimento firmware Master_ESP32_Server (Web Server + SPA) |
| 23/06 a 11/07/2025 | Desenvolvimento firmware Modulo_Cronometro_Principal (Arduino Mega) |
| 14/07 a 01/08/2025 | Desenvolvimento firmwares 4 Arduinos Uno (Nós Local e Visitante) |
| 04/08 a 15/08/2025 | Integração completa, testes de bancada, fiação no chassi |
| 18/08 a 30/08/2025 | Validação em campo, ajustes finos, documentação técnica |

Fonte: Próprio autor, 2025.

---

## 4.2 Manutenção de Aparelhos do Laboratório

Outra atividade desenvolvida durante o estágio foi a manutenção e o conserto de diferentes equipamentos eletrônicos, a partir das demandas que surgiam nos laboratórios e na instituição. Entre os equipamentos atendidos, destacam-se fornos micro-ondas, multímetros e computadores.

Os procedimentos de manutenção variaram conforme o tipo de equipamento e a natureza do defeito apresentado. Inicialmente, era realizada uma avaliação das condições do equipamento, seguida da investigação de possíveis falhas e da identificação dos componentes ou sistemas envolvidos. A partir disso, eram definidos os procedimentos necessários para a realização dos reparos.

Durante essas atividades, foram aplicados conhecimentos relacionados à Eletrônica, à identificação de componentes, à análise de circuitos e à utilização de instrumentos de medição. Também foram empregados procedimentos de segurança adequados às características de cada equipamento, especialmente durante as intervenções em dispositivos alimentados pela rede elétrica.

A diversidade de equipamentos atendidos proporcionou contato com diferentes tipos de defeitos e situações práticas de manutenção, exigindo a adaptação dos procedimentos conforme as características de cada dispositivo. Além da aplicação dos conhecimentos adquiridos durante o curso, essas atividades possibilitaram o aprendizado de novas técnicas e o contato direto com problemas encontrados em equipamentos utilizados no cotidiano.

---

## 4.3 Suporte a Projetos e Minicursos

### 4.3.1 Adaptação de Totem Localizador

Uma das atividades de apoio consistiu na adaptação de um totem já existente, que passou por modificações para assumir uma nova finalidade: disponibilizar um mapa localizador dos ambientes do Instituto Federal de Sergipe. O trabalho envolveu o apoio às alterações necessárias para adequar a estrutura existente à nova proposta de utilização. A atividade exigiu considerar as características do equipamento original e as necessidades da nova aplicação, buscando aproveitar a estrutura disponível e adequá-la à função de orientação e localização dentro da instituição.

### 4.3.2 Montagem de Carrinho Eletrônico Controlado por Bluetooth

Outra atividade envolveu o apoio à montagem e à confecção de um carrinho eletrônico com controle por Bluetooth. O projeto tinha como proposta desenvolver uma plataforma móvel capaz de receber comandos remotamente, permitindo seu deslocamento sem a necessidade de conexão física com um controlador. A aplicação pretendida para o equipamento era possibilitar sua entrada em locais de difícil acesso, onde pudesse realizar filmagens e obter imagens de ambientes que apresentassem limitações para a presença humana. Dessa maneira, o projeto tinha como objetivo integrar recursos de eletrônica, controle e comunicação sem fio em uma estrutura móvel. A participação nessa atividade ocorreu por meio do apoio à montagem e à preparação do sistema, contribuindo para o desenvolvimento do projeto e para a integração de seus elementos eletrônicos. Houve também a adaptação da alimentação, que originalmente utilizava bateria de 9 V, para suporte a duas baterias 18650, garantindo maior autonomia ao equipamento.

### 4.3.3 Minicursos e Apresentação de Projetos

Durante o estágio, foi ministrado um minicurso sobre a plataforma Arduino para duas turmas do curso de Licenciatura em Matemática. A atividade teve como objetivo apresentar aos participantes os recursos da plataforma e demonstrar suas possibilidades de aplicação em projetos envolvendo eletrônica e programação. A realização dos minicursos envolveu a apresentação dos conteúdos e o contato dos participantes com a utilização da plataforma, proporcionando uma oportunidade de compartilhar conhecimentos técnicos de forma acessível ao público-alvo.

Também houve participação em eventos e mostras de projetos realizados no Instituto Federal de Sergipe, contribuindo com a apresentação e a exposição dos trabalhos desenvolvidos. Nessas ocasiões, os projetos eram demonstrados ao público, permitindo apresentar suas propostas, características e possibilidades de aplicação. A participação nesses eventos proporcionou contato com atividades de divulgação científica e tecnológica, além da oportunidade de compartilhar os resultados dos trabalhos desenvolvidos durante o estágio. Também permitiu exercitar a comunicação de conceitos técnicos e a apresentação de soluções eletrônicas a diferentes públicos.

---

## 4.4 Orçamento e Levantamento de Peças

Durante o estágio, também foram realizadas atividades relacionadas ao levantamento de materiais e à elaboração de orçamentos para aquisição de equipamentos e componentes necessários à execução de projetos e à manutenção dos recursos disponíveis nos laboratórios.

Essas atividades envolveram a identificação dos materiais necessários, considerando tanto componentes eletrônicos quanto itens de outras categorias utilizados na montagem e estruturação dos projetos. Também foram realizados levantamentos de peças de reposição para computadores e outros equipamentos, especialmente componentes internos necessários para sua manutenção ou substituição.

A elaboração dos orçamentos exigiu a pesquisa dos itens correspondentes às necessidades identificadas, permitindo reunir informações sobre os materiais disponíveis e seus respectivos custos. Esse procedimento serviu como apoio ao planejamento das aquisições e à avaliação dos recursos necessários para a realização das atividades propostas.

**Tabela 12** - Materiais e orçamentos levantados

| Item | Descrição | Quantidade | Valor Unitário (R$) | Valor Total (R$) |
|---|---|---|---|---|
| Transistores NPN | BC547/BC250 | 70 | 0,50 | 35,00 |
| Resistores 330 Ω | 1/4 W, 5% | 70 | 0,10 | 7,00 |
| Resistores 180 Ω | 1/4 W, 5% | 200 | 0,10 | 20,00 |
| Fonte chaveada 12V | 10A | 1 | 120,00 | 120,00 |
| Roteador TP-Link TL-WR829N | Wireless N 300Mbps | 1 | 85,00 | 85,00 |
| Cabos e conectores | Jumpers, terminais, bornes | 1 kit | 45,00 | 45,00 |
| **Total Estimado** | | | | **312,00** |

Fonte: Próprio autor, 2025.

---

# 5 COMENTÁRIOS E CONCLUSÕES

O estágio desenvolvido proporcionou uma experiência importante para a aplicação e o aprofundamento dos conhecimentos adquiridos ao longo do curso Técnico em Eletrônica. As atividades realizadas abrangeram diferentes áreas de atuação, envolvendo manutenção e recuperação de equipamentos, prototipagem e desenvolvimento de circuitos, programação de microcontroladores e apoio à execução de projetos.

Essa diversidade de experiências permitiu entrar em contato com situações práticas que exigiam análise, planejamento e aplicação de diferentes conhecimentos técnicos. Entre as atividades realizadas, destaca-se a recuperação e modernização do placar eletrônico poliesportivo, que se encontrava sem utilização havia mais de 13 anos. O trabalho envolveu desde a análise de seu funcionamento original e a identificação de defeitos até o desenvolvimento de novos circuitos de controle, sua implementação e integração com uma interface Web para operação remota. Essa atividade representou uma oportunidade de trabalhar com diferentes microcontroladores, plataformas de simulação e ferramentas de programação, além de proporcionar uma experiência abrangente no desenvolvimento e na implementação de sistemas eletrônicos.

A arquitetura distribuída adotada (ESP32 Mestre + 5 Arduinos Escravos) demonstrou-se robusta e escalável. A separação de responsabilidades — rede e interface Web na ESP32, tempo real e cronômetro no Arduino Mega, controle de displays nos Arduinos Uno — garantiu determinismo no cronômetro (livre de stack Wi-Fi/TCP) e simplicidade no roteamento de comandos via UART. A topologia mista de comunicação (ligação direta para o cronômetro via Serial0, cascata/Daisy Chain para os lados Local e Visitante via Serial1 e Serial2) otimizou o uso dos GPIOs da ESP32, requerendo apenas 3 pinos de saída (TX0, TX1, TX2) para controlar 5 microcontroladores escravos.

A eletrônica de potência baseada em chaveamento Low-Side com transistores NPN (BC547/BC250) mostrou-se adequada para os displays Microzon de 12V (ânodo comum, 12 LEDs por segmento em 3 ramos paralelos de 4 série com resistores de 180Ω). A solução de alimentar todos os Arduinos diretamente com 12V no pino VIN (aproveitando os reguladores internos 12V→5V) e alimentar a ESP32 de forma parasita pelo pino 3.3V do Arduino Uno do Set eliminou a necessidade de conversores DC-DC externos, simplificando a montagem e reduzindo pontos de falha.

A interface Web SPA embarcada na Flash da ESP32 (PROGMEM) com botões dedicados de adição e subtração e requisições assíncronas (`fetch API`) proporcionou experiência de uso fluida e responsiva, validada em eventos reais (JIFS 2025, JIFSER 2025) com operação ininterrupta por mais de 6 horas. A rede Wi-Fi isolada via roteador dedicado TP-Link TL-WR829N garantiu estabilidade total, sem interferência da rede institucional do IFS.

As atividades de manutenção também tiveram grande importância durante o estágio, especialmente pelo contato com equipamentos de diferentes características, como fornos micro-ondas, multímetros e computadores. A necessidade de investigar defeitos reais e buscar soluções adequadas contribuiu para o desenvolvimento do raciocínio técnico e da capacidade de análise, além de reforçar a importância dos procedimentos de segurança e da compreensão do funcionamento dos equipamentos antes da realização de qualquer intervenção.

Outro aspecto relevante foi a participação no desenvolvimento de projetos complementares, como a adaptação do totem de localização do IFS e o apoio à montagem de um carrinho eletrônico controlado por Bluetooth. Além disso, a elaboração de orçamentos de materiais, componentes e peças de reposição proporcionou contato com atividades de planejamento e levantamento de recursos necessários à execução de projetos e serviços de manutenção.

A participação em eventos de apresentação de projetos e a ministração de minicursos de Arduino para duas turmas de Licenciatura em Matemática também contribuíram para a formação durante o estágio. Essas experiências permitiram exercitar a comunicação de conhecimentos técnicos, a organização de conteúdos e a apresentação de soluções desenvolvidas na área de Eletrônica, ampliando a experiência para além das atividades realizadas diretamente nos laboratórios.

De maneira geral, o estágio possibilitou o desenvolvimento de competências importantes para a atuação profissional, como autonomia, responsabilidade, organização, capacidade de resolver problemas e adaptação a diferentes situações. Além de permitir a aplicação dos conhecimentos adquiridos durante o curso, proporcionou o contato com novas ferramentas, técnicas e desafios que contribuíram para o aprimoramento da formação técnica.

Assim, o estágio representou uma etapa significativa na formação acadêmica e profissional, proporcionando uma visão mais ampla das possibilidades de atuação na área de Eletrônica e uma aproximação com as responsabilidades e exigências encontradas no ambiente de trabalho.

---

# 6 REFERÊNCIAS BIBLIOGRÁFICAS

ARDUINO. Arduino IDE. Arduino Documentation. Disponível em: https://docs.arduino.cc/software/ide/. Acesso em: 15/01/2026.

ARDUINO. Mega 2560 Rev3. Arduino Documentation. Disponível em: https://docs.arduino.cc/hardware/mega-2560/. Acesso em: 15/01/2026.

ARDUINO. UNO R3. Arduino Documentation. Disponível em: https://docs.arduino.cc/hardware/uno-rev3/. Acesso em: 15/01/2026.

AUTODESK. Tinkercad Circuits. Disponível em: https://www.tinkercad.com/circuits. Acesso em: 15/01/2026.

ESPRESSIF SYSTEMS. ESP32 Series Datasheet. Disponível em: https://documentation.espressif.com/esp32_datasheet_en.html. Acesso em: 15/01/2026.

ESPRESSIF SYSTEMS. ESP32 Arduino Core Documentation. Disponível em: https://github.com/espressif/arduino-esp32. Acesso em: 15/01/2026.

FALSTAD, Paul. Circuit Simulator Applet. Disponível em: https://falstad.com/circuit/. Acesso em: 15/01/2026.

HIKARI FERRAMENTAS. Ferro de Solda Plus-SC-60. Disponível em: https://www.hikariferramentas.com.br/produto/ferro-de-solda-power-60-127v. Acesso em: 15/01/2026.

KAUÃ, Andrey. Placar-eletronico-poliesportivo. GitHub. Disponível em: https://github.com/andreykaua90-blip/placar-eletronico-poliesportivo. Acesso em: 15/01/2026.

LABCENTER ELECTRONICS. Proteus Design Suite. Disponível em: https://www.labcenter.com/. Acesso em: 15/01/2026.

MICROCHIP TECHNOLOGY. ATmega2560 Datasheet. Disponível em: https://www.microchip.com/en-us/product/ATmega2560. Acesso em: 15/01/2026.

MICROCHIP TECHNOLOGY. ATmega328P Datasheet. Disponível em: https://www.microchip.com/en-us/product/ATmega328P. Acesso em: 15/01/2026.

MICROSOFT. Visual Studio Code Documentation. Disponível em: https://code.visualstudio.com/docs. Acesso em: 15/01/2026.

MINIPA. Alicate digital ET-3200. Disponível em: https://www.minipa.com.br/category/alicates/alicates-digitais/et-3200/product. Acesso em: 15/01/2026.

MINIPA. Fonte de Alimentação MPS-3005B. Disponível em: https://www.minipa.com.br/category/instrumentos-de-bancada/fontes-de-alimentacao/mps-3005b/product. Acesso em: 15/01/2026.

ON SEMICONDUCTOR. BC547/BC548/BC549 Datasheet. Disponível em: https://www.onsemi.com/pdf/datasheet/bc547-d.pdf. Acesso em: 15/01/2026.

SOARES, Nicolas Vieira. Relatório de Atividades de Pesquisa — Recuperação e Modernização de Placar Eletrônico Poliesportivo. IFS Campus Aracaju, 2025.

TP-LINK. TL-WR829N User Guide. Disponível em: https://www.tp-link.com/br/support/download/tl-wr829n/. Acesso em: 15/01/2026.

WOKWI. Welcome to Wokwi! Wokwi Docs. Disponível em: https://docs.wokwi.com/. Acesso em: 15/01/2026.

---

**LISTA DE ASSINATURAS**

**Andrey Kauã da Silva Marinho**

| Estagiário |
|---|
| Andrey Kauã da Silva Marinho |

| | | |
|---|---|---|
| Supervisor do Estágio | | Coordenador de Estágio |
| Prof. Rômulo Alves de Oliveira | | Ivanildo de Souza Maciel Júnior |

Aracaju, xx de novembro de 2025