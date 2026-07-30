<p align="center">
  <a href="./README.md">English</a> | <strong>Português (Brasil)</strong>
</p>

---

# Sobre o jogo (PT-BR):
Um Dungeon Crawler em tempo real para terminal, desenvolvido puramente em Python. O projeto tem como objetivo principal explorar e sobretudo aprender a geração procedural de matrizes, lógica de Pathfinding (Flood Fill) para garantir mapas sempre solucionáveis e atualização constante do estado das entidades (Player e IAs de Inimigos) no terminal puro.

<img width="689" height="490" alt="Image" src="https://github.com/user-attachments/assets/8df520b2-3e17-476b-852f-14ead3bc4c95" />

## Destaques e Mecânicas
### 🗺️ Geração Procedural de Mapas: 
Dimensões, obstáculos / hashes "#" e espaços vazios "." com design de vegetação "," gerados dinamicamente a cada nível;
### 🧠 Pathfinding e Validação de Solvabilidade (BFS): 
Garante via algoritmo Flood Fill (função: is_map_solvable()) que nenhum mapa gerado seja impossível de resolver pelo jogador;
### 🕹️ Tempo Real no Terminal: 
Sistema de input não-bloqueante, isto é, o usuário não necessitará apertar ENTER a cada comando de movimentação. Possui suporte multiplataforma via select no Linux e msvcrt no Windows que permite também que as entidades possam agir de forma independente, configurado por padrão para a cada 1 segundo.
### 🤖 IAs de Inimigos Dinâmicas: 
DrunkEnemy: Movimentação errática/aleatória.

<img width="689" height="490" alt="Image" src="https://github.com/user-attachments/assets/a3b79532-6a16-4394-a5d9-bf9cb2338a67" />

SmartEnemy: Perseguição calculada com base na posição do player. 

<img width="689" height="490" alt="Image" src="https://github.com/user-attachments/assets/cf711372-737d-4115-8411-74c1f0e89386" />

### 🔑 Sistema de Objetivos: 
Encontre o baú correto "C" contendo a chave para abrir a porta de saída "D".
### 🎨 Renderização Zero-Flicker: 
Uso de códigos de escape ANSI para sobrescrever o buffer do terminal de forma instantânea sem oscilação constante na tela.  
### 💀 Game Over Personalizado: 
Animação de colapso do terminal e cálculo de pontuação com base em multiplicadores e nos níveis concluídos e baús abertos.
<br>

# 🕹️ Como Jogar
## 🎮 Controles
|TECLA|AÇÃO|
---|---
WASD|	  Mover o Jogador (P)
E|	      Sair do Jogo
ENTER|	  Confirmar / Avançar Nível


<br>

## 🧭 Elementos do Mapa

|SÍMBOLO|SIGNIFICADO|
---|---
"<span style="color:blue">P</span>" Player:|         O jogador.
"<span style="color:red">E</span>" Drunk Enemy:|      Inimigo de movimentação aleatória.  
"<span style="color:purple">E</span>" Smart Enemy:|   Inimigo com IA de perseguição.  
"C" Chest:|                 Baú (pode conter a chave).  
"D" Door:|                  Porta para o próximo nível.  
"#" Obstacle:|              Parede / Barreira intocável.  
"." Empty space:|           Espaço vazio.
"," Grass:|                 Elemento estético de vegetação para os empty spaces. 


<br>
<br>

# 🛠️ Arquitetura e Estrutura Técnica
O projeto foi construído do zero utilizando os fundamentos de Programação Orientada a Objetos (POO) e Herança / Polimorfismo:
<br>
├── entity.py ────── # Classe Abstrata base para todas as entidades (ABC)

├── player.py ────── # Lógica, movimentação  estado do Jogador

├── enemy.py ────── # Implementações de DrunkEnemy e SmartEnemy

├── terminal_utils.py ─── # Manipulação de terminal e leitura assíncrona de inputs

└── map.py ──────── # Classe principal: matrizes, proceduralismo e renderização
<br>
<br>
## 🚀 Como Executar
### Pré-requisitos

- Python 3.10+ instalado.

- Biblioteca rich instalada (para formatação de cores e estilo no terminal)

### Passos
- Primeiro, clone o repositório (coloque o nome exato do repositório em "NAME_HERE"):

```git clone https://github.com/wduarte-dev/NAME_HERE```

- Vá até o diretório onde o repositório foi instalado, por exemplo:

```cd NAME_HERE/game```

- Instale a dependência necessária (rich):

```pip install rich```

- Execute o jogo:

```python main.py```
<br>

### 📊 Cálculo de Pontuação


```( NÍVEL x 10 ) + ( QUANTIDADE DE BAUS * 5 )```

| Variável | Descrição | Multiplicador |
| :--- | :--- | :--- |
| `nível` | Nível da masmorra | x10 |
| `quantidade de baús` | Total de baús coletados | x5 |

## 📝 Licença
Esse projeto é para fins acadêmicos, de estudo pessoal e livre para uso caso se interesse.

Para mais informações, vá para a aba MIT Licence.