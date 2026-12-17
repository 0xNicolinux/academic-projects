# nKey

Gerador de senhas aleatórias desenvolvido em **C# / .NET**. O programa cria uma senha de 16 caracteres utilizando letras maiúsculas, letras minúsculas, dígitos e caracteres especiais.

## Como funciona

A aplicação define um conjunto de caracteres permitidos e seleciona aleatoriamente cada caractere para compor a senha.

Para obter os índices aleatórios, utiliza `RandomNumberGenerator.GetInt32()`, da API de criptografia do .NET, em vez da classe comum `Random`.

O conjunto atualmente utilizado é:

~~~text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
abcdefghijklmnopqrstuvwxyz
0123456789
!@#$%^&*()-+
~~~

A senha gerada é exibida no terminal. O comprimento de 16 caracteres está definido diretamente no código-fonte.

## Tecnologias

- C#
- .NET 10 (Target Framework: `net10.0`)
- `System.Security.Cryptography` — geração de valores aleatórios criptograficamente seguros.

## Requisitos

- .NET 10 SDK.

## Executar

Clone o repositório:

~~~bash
git clone https://github.com/0xNicolinux/academic-projects.git
cd "academic-projects/nKey C#"
~~~

Execute o projeto:

~~~bash
dotnet run --project src/nKey/nKey.csproj
~~~

A aplicação imprime uma senha gerada a cada execução.

## Estrutura do projeto

~~~text
nKey/
├── docs/
│   └── README.md
├── src/
│   └── nKey/
│       ├── nKey.csproj
│       └── Program.cs
└── tests/
~~~

A pasta `docs/` está reservada à documentação complementar e `tests/` à organização de testes do projeto.

## Escopo atual e segurança

O nKey é uma ferramenta pequena de geração de senhas. A implementação consultada gera uma senha de comprimento fixo e a imprime no console; não possui interface gráfica, armazenamento de senhas ou gerenciamento de cofres.

A utilização de um gerador criptograficamente seguro ajuda a evitar previsibilidade na seleção dos caracteres. Ainda assim, a segurança operacional depende também de como a senha é armazenada e utilizada. Evite compartilhar senhas exibidas no terminal.

## Próximas possibilidades

Personalização do comprimento e dos conjuntos de caracteres são evoluções possíveis, mas não fazem parte da implementação atual.