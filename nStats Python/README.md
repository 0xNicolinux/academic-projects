# nStats

Monitor de recursos do sistema para Linux, executado diretamente no terminal e desenvolvido em Python. O nStats acompanha informações de CPU, memória RAM e armazenamento, apresentando os dados em uma interface textual que é atualizada continuamente.

## Recursos

### Processador (CPU)

- Percentual de utilização da CPU.
- Frequência atual de cada CPU lógica, quando disponibilizada pelo sistema.
- Quantidade de núcleos físicos.
- Quantidade de núcleos lógicos.

### Memória RAM

- Percentual de utilização.
- Memória utilizada.
- Memória disponível.

### Armazenamento

- Percentual de utilização da partição raiz (`/`).
- Espaço utilizado, livre e total.

## Tecnologias

- **Python 3**
- **psutil** — coleta de métricas do sistema.
- **subprocess** — limpeza da tela do terminal.

## Requisitos e compatibilidade

- Distribuição Linux.
- Python 3.
- pip.

O script utiliza o comando `clear` para redesenhar a tela e consulta a partição raiz do sistema. A implementação está direcionada a ambientes Linux.

## Instalação

Clone o repositório e acesse a pasta:

~~~bash
git clone https://github.com/0xNicolinux/academic-projects.git
cd "academic-projects/nStats Python"
~~~

Instale as dependências:

~~~bash
pip install -r requirements.txt
~~~

## Execução

~~~bash
python3 src/main.py
~~~

O programa permanece em execução e atualiza as informações continuamente. Para encerrá-lo, pressione `Ctrl + C`.

## Exemplo de saída

~~~text
╔═════════════════════════════╗
║       Nicolinux-nStats      ║
║     Monitor de Recursos     ║
╚═════════════════════════════╝

Uso da CPU: 12.4%
CPU 0: 2.87 GHz
CPU 1: 2.89 GHz
Núcleos físicos: 1
Núcleos lógicos: 2

Uso de RAM: 55.0%
RAM usada: 4.3 GB
RAM disponível: 3.5 GB

Uso do disco: 33.2%
Espaço usado: 9.9 GB
Espaço livre: 19.8 GB
Espaço total: 31.3 GB
------------------------------
~~~

Os números acima são ilustrativos. Os resultados reais dependem do hardware, do sistema operacional e da carga de trabalho.

## Estrutura

~~~text
nStats/
├── README.md
├── requirements.txt
└── src/
    └── main.py
~~~

## Escopo

O nStats é um utilitário de terminal enxuto para observar métricas básicas do sistema. No momento, a coleta de armazenamento considera a partição raiz e a interface foi implementada para Linux.