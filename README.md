[readme.md](https://github.com/user-attachments/files/36100114/readme.md)
# controle-do-chrome-dino-por-vis-o-computacional-e-aprendizado-de-m-quina# 🦖 Controle do Chrome Dino por Visão Computacional e Aprendizado de Máquina

![Python](https://img.shields.io/badge/Python-3.11.9-blue?logo=python&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.9-0097A7?logo=google&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Random%20Forest-F7931E?logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)
![Acessibilidade](https://img.shields.io/badge/Foco-Acessibilidade%20Digital-2F9E41)

Sistema de **Interação Humano-Computador (IHC)** e **Tecnologia Assistiva** desenvolvido para controlar o jogo eletrônico *Dinossauro do Google* (`chrome://dino`) em tempo real por meio de gestos manuais, utilizando apenas a câmera de um smartphone e processamento local em CPU (sem necessidade de GPU dedicada ou sensores de profundidade).

> Projeto acadêmico desenvolvido no **Instituto Federal de Educação, Ciência e Tecnologia de Minas Gerais (IFMG) – Campus Bambuí**.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Arquitetura do Sistema](#-arquitetura-do-sistema)
- [Gestos Mapeados e Dataset](#-gestos-mapeados-e-dataset)
- [Resultados Experimentais](#-resultados-experimentais)
- [Pré-requisitos e Instalação](#-pré-requisitos-e-instalação)
- [Como Executar](#-como-executar)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Gerando um Executável Standalone (.exe)](#-gerando-um-executável-standalone-exe)
- [Autor](#-autor)

---

##  Sobre o Projeto

Periféricos físicos convencionais (teclados, mouses e controles) impõem barreiras significativas de acessibilidade a usuários com limitações motoras nos membros superiores. Por outro lado, soluções comerciais de captura de movimento possuem custo elevado e abordagens simples baseadas em segmentação de cor de pele são frágeis a variações de iluminação.

Este projeto resolve esse problema por meio de um pipeline leve e de baixo custo:
1. **Aquisição Móvel:** Utiliza o smartphone como webcam sem fio/USB via **IP Webcam** ou **Iriun Webcam**.
2. **Extração Geométrica:** Emprega o **MediaPipe Hands** para detectar 21 marcos anatômicos (*landmarks*) da mão, reduzindo uma imagem RGB de $640 \times 480$ pixels ($921.600$ valores) a um vetor esparso de $42$ coordenadas normalizadas $(x_i, y_i) \in [0, 1]$.
3. **Classificação Supervisionada:** Treina um comitê **Random Forest** ($100$ árvores de decisão) sobre um conjunto de dados próprio.
4. **Atuação em Tempo Real:** Utiliza captura assíncrona *multithread* e uma máquina de estados finitos com pulso temporizado de $80\text{ ms}$ para emular comandos de teclado sem atraso perceptível.

---

## ⚙️ Arquitetura do Sistema

O pipeline opera em duas fases distintas:

- **Etapa Offline (Coleta e Treinamento):**
  $$\text{Vídeo Móvel} \rightarrow \text{MediaPipe Hands} \rightarrow \text{dataset\_maos.csv} \rightarrow \text{Divisão Estratificada (80/20)} \rightarrow \text{Random Forest} \rightarrow \text{modelo\_gestos.pkl}$$

- **Etapa Online (Inferência e Controle):**
  $$\text{Thread Assíncrona (CameraSemAtraso)} \rightarrow \text{Vetor } \mathbb{R}^{42} \rightarrow \text{Predição } (\text{n\_jobs}=1) \rightarrow \text{Máquina de Estados} \rightarrow \text{PyAutoGUI}$$

---

##  Gestos Mapeados e Dataset

O conjunto de dados próprio (`dataset_maos.csv`) conta com **670 amostras** rotuladas com variações controladas de translação, distância e inclinação do punho:

| Classe | Gesto Anatômico | Comando Emulado | Amostras | Proporção |
| :---: | :--- | :--- | :---: | :---: |
| **0 – Neutro** | Mão relaxada em posição natural de repouso(substituido temporariamente para punho fechado) | Nenhuma tecla (corrida contínua) | 255 | 38,06% |
| **1 – Pular** | Mão aberta com todos os dedos estendidos | Pressionar `space` (pulso de $80\text{ ms}$) | 175 | 26,12% |
| **2 – Abaixar(temporariamente desativado)** | Punho fechado com dedos flexionados | Manter `down` pressionada | 240 | 35,82% |
| **Total** | — | — | **670** | **100,00%** |

---

##  Resultados Experimentais

Na avaliação sobre o conjunto de teste estratificado ($20\% = 134\text{ amostras}$ inéditas), o modelo alcançou **100,00% de acurácia**:

- **Precisão / Revocação / F1-Score:** `1.00` em todas as classes.
- **Matriz de Confusão:** $51$ acertos na Classe 0, $35$ na Classe 1 e $48$ na Classe 2 ($0$ falsos positivos/negativos).
- **Desempenho em Tempo Real:** Latência de processamento reduzida de $>400\text{ ms}$ para **$<30\text{ ms}$ por quadro**, mantendo taxa de atualização de **25 a 30+ FPS** em CPU convencional.

---

## 🛠️ Pré-requisitos e Instalação

> **Importante:** A biblioteca `mediapipe==0.10.9` exige **Python 3.11** (versões superiores como Python 3.13/3.14 apresentam incompatibilidade com o submódulo `solutions`).

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/controle-dino-visao-computacional.git
   cd controle-dino-visao-computacional
   ```

2. **Crie e ative um ambiente virtual com Python 3.11:**
   ```bash
   py -3.11 -m venv venv
   .\venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install opencv-python mediapipe==0.10.9 pandas scikit-learn pyautogui
   ```

4. **Configure a câmera no smartphone:**
   - **Android (IP Webcam):** Inicie o servidor no app, ajuste a resolução para `640x480` e anote a URL exibida (ex.: `http://192.168.0.15:8080/video`).
   - **Android / iOS (Iriun Webcam):** Conecte o celular e o PC na mesma rede Wi-Fi (ou USB) com o cliente Iriun aberto em ambos e utilize o índice numérico da câmera (ex.: `0`).

---

##  Como Executar

### 1. Coleta de Dados (Opcional, caso deseje criar seu próprio dataset)
```bash
python coleta_dados.py
```
Pressione as teclas `0`, `1` ou `2` para registrar amostras de cada gesto e `Q` para encerrar.

### 2. Treinamento do Modelo
```bash
python treinamento.py
```
Lê o arquivo `dataset_maos.csv`, exibe as métricas de avaliação e gera o modelo serializado `modelo_gestos.pkl`.

### 3. Jogar em Tempo Real
1. Abra o Google Chrome e acesse `chrome://dino`.
2. Execute o script de controle:
   ```bash
   python jogar_dinossauro.py
   ```
3. **Clique dentro da janela do Google Chrome** para manter o foco ativo no jogo e utilize os gestos da mão. Pressione `Q` na janela da câmera para sair.

---

##  Estrutura do Repositório

```text
├── coleta_dados.py          # Captura de vídeo, extração de 21 landmarks e geração do CSV
├── treinamento.py           # Divisão estratificada, treinamento Random Forest e exportação .pkl
├── jogar_dinossauro.py      # Motor de inferência multithread e controle via PyAutoGUI
├── dataset_maos.csv         # Conjunto de dados tabular (670 amostras × 43 colunas)
├── modelo_gestos.pkl        # Classificador Random Forest treinado e serializado
├── LEIA_ME_COMO_USAR.txt    # Guia simplificado para usuários finais
└── README.md                # Documentação técnica do repositório
```

---

##  Gerando um Executável Standalone (.exe)

Para distribuir o projeto em computadores sem Python instalado:

```bash
pip install pyinstaller
pyinstaller --onefile --collect-all mediapipe --collect-submodules sklearn jogar_dinossauro.py
```

Após a compilação, copie o arquivo `modelo_gestos.pkl` para dentro da pasta `dist/` ao lado do `jogar_dinossauro.exe`.

---

##  Autor

**João Pedro Rodrigues de Lima**  
Instituto Federal de Educação, Ciência e Tecnologia de Minas Gerais (IFMG) – *Campus* Bambuí
