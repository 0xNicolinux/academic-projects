# Gerador de Nomes para Personagens

Aplicação de terminal em **Python** que cria personagens aleatórios para RPG. A cada execução, combina um nome, uma classe, uma raça e atributos numéricos, apresentando a ficha gerada ao usuário.

## Funcionalidades

- Sorteio de nomes a partir de uma lista predefinida.
- Seleção aleatória de classes e raças de fantasia.
- Geração de sete atributos com valores entre 1 e 20:
  - Força
  - Percepção
  - Resistência
  - Carisma
  - Inteligência
  - Agilidade
  - Sorte
- Identificação e exibição do maior atributo da ficha.

As listas de nomes, classes e raças estão definidas no próprio código. Os resultados podem se repetir entre execuções, pois cada personagem é gerado por sorteio independente.

## Tecnologias e requisitos

- Python 3.8 ou superior.
- Biblioteca padrão `random`; não há dependências externas.

## Executar

Clone o repositório:

~~~bash
git clone https://github.com/0xNicolinux/Gerador-de-nomes-para-personagens.git
cd Gerador-de-nomes-para-personagens
~~~

Execute:

~~~bash
python3 main.py
~~~

No Windows, também é possível utilizar:

~~~powershell
python main.py
~~~

## Exemplo de saída

~~~text
======================================
       GERADOR DE PERSONAGENS
======================================
Seu novo personagem está pronto!

Nome: Ayla
Classe: Arqueiro
Raça: Elfo

Atributos:
Força: 14
Percepção: 9
Resistência: 17
Carisma: 12
Inteligência: 15
Agilidade: 18
Sorte: 6

O maior atributo é Agilidade com 18 pontos!

Boa aventura!
~~~

A saída acima é ilustrativa; nome, classe, raça e valores mudam de acordo com os sorteios.

## Organização do código

~~~text
.
├── main.py
├── README.md
└── .gitignore
~~~

O arquivo `main.py` contém as listas de opções, a função de geração da ficha (`generate_character()`), a identificação do maior atributo (`max_attribute()`) e o fluxo de apresentação (`main()`).

## Conceitos praticados

- Variáveis, listas e dicionários.
- Laços de repetição e condicionais.
- Funções e valores de retorno.
- Geração de valores aleatórios.
- Iteração sobre dicionários e formatação com f-strings.

## Licença

Não há um arquivo de licença identificado na estrutura consultada. Consulte o responsável pelo projeto antes de reutilizar ou redistribuir o código.