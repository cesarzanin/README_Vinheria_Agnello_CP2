# 🍷 Vinheria Agnello - Sistema de Monitoramento Ambiental com Arduino

## 👥 Integrantes
- **Pedro Olavo Jung da Silva** – RM567182  
- **César André Zanin Filho** – RM567615  
- **Murilo Jeronimo Ferreira Nunes** – RM560641  
- **Gabriel Amparo Evangelista Santos** – RM568274  
- **Vinicius Kozonoe** – RM567264  

## Mapeamento
- LCD I2C: VCC=5V, GND=GND, SDA=A4, SCL=A5
-  DHT22:   VCC=5V, DATA=2, GND=GND
-  RTC DS1307: VCC=5V, GND=GND, SDA=A4, SCL=A5
-  LDR (módulo): AO=A0, VCC=5V, GND=GND
-  Joystick: VERT=A1, HORS=A3, SW=7, VCC=5V, GND=GND
-  LEDs: Vermelho=3, Amarelo=4, Verde=5
-  Buzzer: 6 (ativo-alto), GND

---

## 🖼️ Montagem do Circuito
![Circuito Arduino](sistema.png)

---

## 🧠 Descrição do Projeto

Este projeto implementa um **sistema de monitoramento de temperatura, umidade e luminosidade** para uma vinheria.  
O sistema utiliza o **Arduino Uno** em conjunto com sensores **DHT22** (temperatura e umidade), **LDR** (luminosidade) e **RTC DS1307** (relógio em tempo real), além de **LEDs indicadores** e **buzzer** para sinalizar o estado do ambiente.

### ⚙️ Principais Funcionalidades
- Leitura contínua de **temperatura**, **umidade** e **luminosidade**.  
- Exibição das medições no **display LCD 16x2** com interface **I2C**.  
- Classificação dos estados em:
  - 🟢 **Ótimo**
  - 🟡 **Alerta**
  - 🔴 **Crítico**
- **Alarme sonoro e visual** quando os valores atingem níveis críticos.  
- **Armazenamento de registros (logs)** em **EEPROM** com data e hora via **RTC**.  
- Navegação por **joystick**, permitindo visualizar logs, trocar idioma e acessar menu.  
- **Senha de acesso**, **animação de introdução** e **alternância entre idiomas (PT/EN)**.  

---

## 💾 Bibliotecas Utilizadas
- `Wire.h`  
- `LiquidCrystal_I2C.h`  
- `DHT.h`  
- `RTClib.h`  
- `EEPROM.h`  
- `math.h`  
- `avr/wdt.h`

---

## 🧩 Sensores e Componentes
- Arduino Uno  
- Sensor DHT22  
- Sensor de luminosidade LDR  
- Módulo RTC DS1307  
- Display LCD 16x2 (I2C)  
- Joystick analógico  
- LEDs (verde, amarelo, vermelho)  
- Buzzer piezoelétrico  
- Resistores diversos  

---

## 🔍 Funcionamento
O sistema coleta dados ambientais e exibe no LCD o status de cada parâmetro.  
Quando detecta condições de alerta ou críticas, aciona os LEDs correspondentes e o buzzer.  
Todos os eventos são registrados na EEPROM com data e hora para consulta posterior.

Quando em estado "ótimo", o buzzer não apita;
Quando em estado de "alerta", o buzzer apita por três segundos e para por dois, assim repetindo;
Quando em estado "crítico", o buzzer apitará sem cessar;

Ao ligar o monitor, o sistema pedirá uma senha para iniciar seus serviços, e para colocar essa senha, deve-se arrastar o joystick 4 vezes para baixo. Após isso, o lcd te mostrará os dados de humidade, luminosidade e temperatura (baixo e cima no joystick no formato carrossel), ao levar o joystick à esquerda, ele lhe mostrará os logs salvos. Mas, se decidir arrastar para a direita, você acessará o Menu, com opções de troca de liguagem, troca de Celsius p/ Farenheint, apagamento total de logs e reínicio manual do sistema!

---

## 🧾 Código-Fonte
O código completo se encontra no arquivo principal do projeto:  
[https://wokwi.com/projects/445632296245402625]

---

📡 **Projeto desenvolvido para monitoramento inteligente da Vinheria Agnello.**
