# Placar Eletrônico Poliesportivo — Sistema de Controle via Wi-Fi

**Relatório de Estágio Supervisionado Obrigatório**  
**Instituto Federal de Educação, Ciência e Tecnologia de Sergipe (IFS) — Campus Aracaju**  
**Curso Técnico Integrado em Eletrônica**  
**Aluno:** Andrey Kauã da Silva Marinho  
**Orientador:** Prof. Rômulo Alves de Oliveira  
**Período:** 22/04/2025 a 30/08/2025 (4h/dia, 13h–17h)  
**Ano de Conclusão:** 2025  

---

## 1. Visão Geral

Este repositório contém o firmware, a documentação técnica e o relatório final do projeto de modernização de um placar eletrônico poliesportivo de grande porte, originalmente inoperante há mais de 13 anos. O trabalho foi desenvolvido como requisito para conclusão do Ensino Médio e obtenção do diploma de Técnico de Nível Médio Integrado em Eletrônica.

O sistema implementa uma **arquitetura de processamento distribuído (Mestre-Escravo)**:

- **Mestre:** ESP32 — servidor Web HTTP (SPA em PROGMEM), roteador de comandos via 3 UARTs independentes (9600 bps, 8N1)
- **Escravos:** 1 Arduino Mega 2560 (cronômetro principal, 5 dígitos, 35 GPIOs, sirene 12V) + 4 Arduino Uno organizados em 2 cascatas Daisy Chain (lado Local e lado Visitante) para controle de pontuação, faltas, período/set e tempos técnicos

A interface de controle é uma **Single Page Application responsiva** acessível via Wi-Fi em rede isolada (roteador dedicado TP-Link TL-WR829N, IP fixo 192.168.1.200), sem dependência da rede corporativa do IFS.

---

## 2. Estrutura do Repositório

```
placar-eletronico-poliesportivo/
├── assets/                    # Imagens do hardware (display, esquemáticos, foto do placar)
├── docs/
│   ├── Documentacao_Tecnica.pdf                    # Documentação técnica completa
│   ├── Documentação Técnica (Revisada) Placar Eletrônico.pdf
│   ├── Relatorio_Estagio_Supervisionado_Andrey_Kaua.docx   # Relatório final (modelo do professor)
│   ├── Relatorio_Estagio_Supervisionado_Andrey_Kaua.md     # Versão em Markdown
│   ├── REFERENCIAS.md                               # Referências bibliográficas (20 fontes)
│   ├── Figura_2.2_Arquitetura_Distribuida.drawio    # Diagrama arquitetura Mestre-Escravo
│   ├── Figura_2.4_Chaveamento_LowSide.drawio        # Diagrama chaveamento NPN Low-Side
│   └── Figura_2.10_Alimentacao.drawio               # Diagrama alimentação 12V/3.3V parasita
├── firmware/
│   ├── Master_ESP32_Server/           # ESP32: Web Server + SPA + roteamento UART
│   ├── Modulo_Cronometro_Principal/   # Arduino Mega: cronômetro 5 dígitos + sirene
│   ├── Node_Local_Controlador/        # Arduino Uno (Nó 1 Local): faltas + tempo técnico + relay
│   ├── Node_Local_Display/            # Arduino Uno (Nó 2 Local): pontuação local (dezena/unidade/centena)
│   ├── Node_Visitante_Controlador/    # Arduino Uno (Nó 1 Visitante): faltas + set + relay + alimenta ESP32
│   └── Node_Visitante_Display/        # Arduino Uno (Nó 2 Visitante): pontuação visitante
├── index.html                         # Interface Web SPA (versão standalone para GitHub Pages)
└── README.md                          # Este arquivo
```

---

## 3. Especificações Técnicas

| Função | Especificação |
|--------|---------------|
| **Cronômetro principal** | 5 dígitos (00:00.0), base de tempo 100 ms, aritmética inteira (módulo/divisão), sem `delay()` |
| **Pontuação (Local/Visitante)** | 0 a 199 (3 dígitos cada) |
| **Faltas (Local/Visitante)** | 0 a 19 (2 dígitos cada) |
| **Período / Set** | 0 a 9 (1 dígito) |
| **Tempos Técnicos** | T1, T2 (Local); T3, T4 (Visitante) — lógica invertida (LOW = aceso) |
| **Sirene** | Automática, 3 segundos ao final da contagem regressiva |
| **Comunicação Mestre-Escravo** | 3 UARTs independentes: Serial0 (TX0→Mega), Serial1 (TX1→Local), Serial2 (TX2→Visitante) — 9600 bps, 8N1 |
| **Interface de controle** | Web Server HTTP (SPA) via Wi-Fi 2.4 GHz, fetch API, rotas mapeadas 1:1 para comandos UART |
| **Rede Wi-Fi** | Isolada via roteador TP-Link TL-WR829N, IP fixo 192.168.1.200 |
| **Alimentação displays** | 12V DC, ânodo comum, 12 LEDs/segmento (3 ramos × 4 série, 180 Ω/ramo) |
| **Chaveamento** | Low-Side com transistores NPN (BC547/BC250), resistor de base 330 Ω |
| **Alimentação MCUs** | 12V no VIN de todos os Arduinos (regulador interno 12V→5V); ESP32 parasita no pino 3.3V do Uno do Set |
| **Aterramento** | GND unificado (estrela) obrigatório — fonte 12V, MCUs, emissores dos transistores, ESP32 |

---

## 4. Arquitetura de Comunicação

```
┌─────────────────────────────────────────────────────────────────┐
│                        ESP32 (Mestre)                           │
│  Web Server (porta 80)  │  SPA em PROGMEM  │  3 UARTs @ 9600  │
└──────────┬──────────────┬─────────────────┬────────────────────┘
           │              │                 │
     ┌─────▼─────┐  ┌─────▼─────┐   ┌──────▼──────┐
     │ Serial0   │  │ Serial1   │   │ Serial2     │
     │ (TX0/GPIO1)│  │ (TX1/GPIO22)│  │ (TX2/GPIO19)│
     └─────┬─────┘  └─────┬─────┘   └──────┬──────┘
           │              │                 │
     ┌─────▼─────┐  ┌─────▼─────┐   ┌──────▼──────┐
     │ Arduino   │  │ Daisy     │   │ Daisy       │
     │ Mega 2560 │  │ Chain     │   │ Chain       │
     │ (Cronô-   │  │ LOCAL:    │   │ VISITANTE:  │
     │  metro)   │  │ Nó1→Nó2   │   │ Nó1→Nó2     │
     └───────────┘  └───────────┘   └─────────────┘
```

**Protocolo textual (UART):** Comandos ASCII terminados em `\n` (Line Feed). Exemplos: `AU_PONT_LO`, `DI_FAL_VI`, `CRESCENTE`, `RESETAR`, `PAUSAR`. Mapeamento 1:1 entre rotas HTTP (`/local_pontuacao`, `/visitante_falta_menos`, `/crescente`, `/confirmar`, etc.) e comandos UART.

---

## 5. Eletrônica de Potência (Chaveamento Low-Side)

- **Displays:** Microzon DÍGITO 24 CM, fenolite face simples, 12V ânodo comum
- **Segmento:** 12 LEDs vermelho alto brilho (3 ramos paralelos × 4 série) + resistor 180 Ω/ramo → ~17,8 mA/ramo, ~53 mA/segmento
- **Chaveamento:** Transistor NPN (BC547/BC250) em emissor comum (Low-Side)
  - Base: 5V do Arduino via resistor 330 Ω → saturação → coletor conecta segmento ao GND
  - Emissor: GND comum (estrela)
- **Sirene 12V:** Acionada pelo pino 45 do Mega via mesmo princípio Low-Side + diodo flyback 1N4007
- **Quantidades:** 63 transistores (7 seg × 9 displays) + 1 sirene = 64; 189 resistores 180 Ω; 64 resistores 330 Ω; 756 LEDs; 1 diodo 1N4007

---

## 6. Firmware — 6 Módulos Independentes

| Módulo | MCU | Função Principal |
|--------|-----|------------------|
| `Master_ESP32_Server` | ESP32 | Web Server, SPA, Wi-Fi, roteamento HTTP→UART (3 UARTs) |
| `Modulo_Cronometro_Principal` | Arduino Mega 2560 | Base de tempo 100 ms (inteira), 35 GPIOs para 5 displays, sirene, máquina de estados |
| `Node_Local_Controlador` | Arduino Uno | Faltas Local (0–19), Tempos Técnicos T1/T2, relay pontuação → Nó 2 |
| `Node_Local_Display` | Arduino Uno | Pontuação Local (0–199) em 2 displays (dezena/unidade + centena), LED centena (A0) |
| `Node_Visitante_Controlador` | Arduino Uno | Faltas Visitante (0–19), Período/Set (0–9), Tempos Técnicos T3/T4, relay pontuação → Nó 2, alimenta ESP32 (3.3V) |
| `Node_Visitante_Display` | Arduino Uno | Pontuação Visitante (0–199) em 2 displays, LED centena (A0) |

**Ciclo de desenvolvimento:** Simulação (Wokwi/Tinkercad/Falstad/Proteus) → Protoboard → Integração no chassi → Testes integrados → Validação em campo (partida simulada 30 min).

---

## 7. Interface Web (SPA)

- **Tecnologia:** HTML/CSS/JS embutido na Flash da ESP32 via `PROGMEM` (constante `index_html`) — economiza RAM
- **Comunicação:** `fetch()` assíncrono para rotas HTTP da ESP32 → resposta imediata sem recarregar página
- **Controles:** Botões dedicados `+` e `-` para cada função (pontuação, faltas, tempo técnico, set, cronômetro)
- **Cronômetro:** Campo numérico para minutos → "Confirmar" → "Crescente" ou "Decrescente"
- **Responsiva:** Funciona em desktop e mobile (testado)
- **Deploy:** Disponível em https://andreykaua90-blip.github.io/placar-eletronico-poliesportivo/ (versão estática do `index.html`)

---

## 8. Metodologia e Ferramentas

**Ferramentas de desenvolvimento:**
- Arduino IDE 2.x — firmware
- Visual Studio Code — edição HTML/CSS/JS
- Wokwi — simulação ESP32 + Arduinos + displays
- Tinkercad Circuits — simulação circuitos básicos
- Falstad Circuit Simulator — análise chaveamento transistores
- Proteus Design Suite — simulação circuitos completos

**Instrumentação (bancada):**
- Fonte chaveada Minipa MPS-3005B (0–30V, 5A)
- Alicate amperímetro Minipa ET-3200
- Ferro de solda Hikari Plus SC-60 (50W)
- Estanho Gobix Sn60Pb40 (250g)
- Computador Dell OptiPlex 3050 SFF (8GB RAM, SSD 512GB)

**Etapas do projeto:**
1. Análise do equipamento original, abertura, mapeamento interno (22/04–02/05/2025)
2. Reparos na eletrônica de potência, substituição de transistores, ressoldagem (05–16/05/2025)
3. Projeto da arquitetura distribuída, pinagem, protocolo UART (19–30/05/2025)
4. Desenvolvimento firmware ESP32 (02–20/06/2025)
5. Desenvolvimento firmware Mega (23/06–11/07/2025)
6. Desenvolvimento 4 firmwares Uno (14/07–01/08/2025)
7. Integração completa, testes, fiação no chassi (04–15/08/2025)
8. Validação em campo, ajustes, documentação (18–30/08/2025)

---

## 9. Atividades Complementares (Estágio)

Além do projeto principal, o estágio contemplou:
- **Manutenção de equipamentos do laboratório:** fornos micro-ondas, multímetros, computadores
- **Suporte a projetos:** adaptação de totem de localização do IFS; apoio a carrinho eletrônico Bluetooth (adaptação para 2× baterias 18650)
- **Minicursos:** Arduino para 2 turmas de Licenciatura em Matemática
- **Eventos:** Participação em mostras e apresentações de projetos no IFS
- **Orçamentos:** Levantamento de materiais, componentes e peças de reposição (Tabela 12 do relatório)

---

## 10. Como Compilar e Gravar

### Pré-requisitos
- Arduino IDE 2.x com suporte a **ESP32** (Gerenciador de Placas: `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`)
- Placas: **ESP32 Dev Module**, **Arduino Mega 2560**, **Arduino Uno**

### Ordem de gravação (importante)
1. `Master_ESP32_Server` → ESP32
2. `Modulo_Cronometro_Principal` → Arduino Mega 2560
3. `Node_Local_Controlador` → Arduino Uno (Nó 1 Local)
4. `Node_Local_Display` → Arduino Uno (Nó 2 Local)
5. `Node_Visitante_Controlador` → Arduino Uno (Nó 1 Visitante)
6. `Node_Visitante_Display` → Arduino Uno (Nó 2 Visitante)

### Configurações da ESP32 (no código)
```cpp
const char* ssid = "PLACAR_IFS";        // Rede do roteador dedicado
const char* password = "senha123";       // WPA2-PSK
IPAddress local_IP(192, 168, 1, 200);   // IP fixo
IPAddress gateway(192, 168, 1, 1);
IPAddress subnet(255, 255, 255, 0);
```

---

## 11. Documentação e Relatório

| Arquivo | Descrição |
|---------|-----------|
| `docs/Relatorio_Estagio_Supervisionado_Andrey_Kaua.docx` | **Relatório final** seguindo modelo do professor (ABNT), ~7.500 palavras, 15 figuras, 12 tabelas, numeração sequencial, ano 2025, termo "estágio" consistente |
| `docs/Relatorio_Estagio_Supervisionado_Andrey_Kaua.md` | Versão Markdown do relatório |
| `docs/REFERENCIAS.md` | 20 referências bibliográficas relevantes (Arduino, ESP32, Microchip, ON Semi, Falstad, Wokwi, Tinkercad, Proteus, Hikari, Minipa, TP-Link, GitHub do projeto, relatório do Nicolas) |
| `docs/Documentacao_Tecnica.pdf` | Documentação técnica completa do hardware |
| `docs/Figura_*.drawio` | Diagramas editáveis (Draw.io) — exportar como PNG (Escala 1.5, Fundo transparente) para inserir no `.docx` |

---

## 12. Licença

Este projeto foi desenvolvido no âmbito de estágio curricular obrigatório no IFS Campus Aracaju. O código-fonte é disponibilizado para fins educacionais e de documentação técnica.

---

## 13. Contato

**Andrey Kauã da Silva Marinho**  
- GitHub: [@andreykaua90-blip](https://github.com/andreykaua90-blip)  
- Repositório do projeto: https://github.com/andreykaua90-blip/placar-eletronico-poliesportivo  
- Interface Web (demo): https://andreykaua90-blip.github.io/placar-eletronico-poliesportivo/  

**Orientador:** Prof. Rômulo Alves de Oliveira  
**Instituição:** IFS — Campus Aracaju, Coordenadoria do Curso de Eletrotécnica, Laboratório de Eletrônica Digital (Sala 29)

---

> **Nota:** Para entregar o relatório, abra o arquivo `.docx` em `docs/`, insira as 15 imagens nas posições indicadas pelas chamadas no texto (ex: "A **Figura 1** mostra..."), exporte os 3 arquivos `.drawio` como PNG (Escala 1.5, Fundo transparente), substitua os placeholders, salve como PDF e submeta.