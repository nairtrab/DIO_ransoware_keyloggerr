# Estudo dos códigos de ransomware e keylogger

## 1. Introdução

Este documento apresenta uma análise acadêmica de dois códigos desenvolvidos para estudar conceitos de segurança da informação: um exemplo de ransomware escrito em Python e um exemplo de monitoramento de teclado com a biblioteca `pynput`.

O objetivo é documentar o funcionamento geral dos códigos enviados, identificar os conceitos estudados, registrar os problemas encontrados durante o desenvolvimento e refletir sobre os riscos que essas técnicas representam. A análise tem finalidade educacional e defensiva. Não apresenta instruções para utilizar os programas contra terceiros, capturar informações privadas ou causar perda de dados.

## 2. Estudo do ransomware

### 2.1. Objetivo e conceito

Ransomware é uma categoria de software malicioso que impede o acesso aos dados da vítima, frequentemente por meio de criptografia, e exige alguma forma de pagamento para supostamente restaurar o acesso. Esse tipo de ameaça pode afetar pessoas, empresas e instituições, causando interrupção de atividades e prejuízos.

O Código foi escrito em Python e utiliza a biblioteca `cryptography`, por meio do módulo Fernet. A proposta aparente do programa é gerar uma chave, localizar arquivos em uma pasta de teste, criptografá-los e criar um arquivo de mensagem. Esses elementos permitem estudar conceitos de criptografia simétrica, manipulação de arquivos e impacto de um incidente de ransomware.

### 2.2. Análise do Código

O código foi organizado em funções, cada uma com uma responsabilidade:

- `gerar_chave()`: tem a finalidade de criar uma chave Fernet e gravá-la em um arquivo chamado `chave.key`.
- `carregar_chave()`: lê a chave armazenada para que ela possa ser utilizada na operação criptográfica.
- `criptografar_arquivo(arquivo, chave)`: representa a etapa de leitura do conteúdo de um arquivo, aplicação da criptografia e gravação do resultado.
- `encontrar_arquivos(diretorio)`: percorre uma pasta e suas subpastas para identificar arquivos que seriam considerados pelo programa.
- `criar_mensagem_restage()`: cria um arquivo de texto com uma mensagem relacionada ao bloqueio dos dados e à exigência de pagamento.
- `main()`: organiza a sequência geral do programa, chamando as funções anteriores.

A separação em funções é um aspecto positivo do ponto de vista da organização do código, pois torna mais fácil compreender a finalidade de cada etapa. Também permite estudar como diferentes partes de um programa são reunidas por uma função principal.

### 2.3. Conceitos aprendidos

**Criptografia simétrica:** o Fernet utiliza uma chave secreta para proteger e recuperar os dados. A chave precisa ser preservada com segurança; sem ela, a recuperação do conteúdo criptografado pode não ser possível.

**Arquivos binários:** imagens, documentos e outros formatos podem conter bytes que não devem ser tratados como texto comum. Por isso, operações de leitura e gravação de dados criptográficos utilizam modos binários.

**Organização por funções:** dividir o programa em funções facilita a leitura, os testes e a identificação de erros.

**Percorrimento de diretórios:** a biblioteca `os` permite navegar por pastas e subpastas. Esse recurso é útil em tarefas administrativas legítimas, mas também pode ampliar o impacto de um programa malicioso.

**Integridade e recuperação:** um exercício responsável precisa considerar não apenas como os dados são protegidos, mas também como os arquivos originais são preservados e como a recuperação é testada.

### 2.4. Reflexão sobre riscos e prevenção

O estudo mostra que a criptografia, por si só, é uma tecnologia legítima. O risco depende de como ela é utilizada. Quando um programa criptografa arquivos sem autorização, impede o acesso do proprietário e associa essa ação a uma exigência de pagamento, a técnica passa a fazer parte de um comportamento malicioso.

Para reduzir os riscos, é importante manter cópias de segurança desconectadas ou protegidas contra alterações, atualizar sistemas e programas, limitar permissões de acesso, desconfiar de anexos e programas desconhecidos e utilizar soluções de segurança. Também é importante testar procedimentos de restauração, pois um backup que nunca foi testado pode não estar disponível quando necessário.

## 3. Estudo do keylogger

### 3.1. Objetivo e conceito

Keylogger é o nome dado a uma ferramenta que registra eventos de teclado. Dependendo de sua implementação, pode capturar informações digitadas pelo usuário, inclusive dados privados. Por essa razão, esse tipo de recurso apresenta riscos importantes à privacidade e à segurança.

O segundo Código utiliza a biblioteca `pynput`, que permite interagir com eventos de dispositivos de entrada. O código define um conjunto de teclas a ignorar e uma função chamada `on_press`, executada quando uma tecla é pressionada. Na versão enviada, a lógica tenta gravar caracteres e representações de teclas em um arquivo chamado `log.txt`.

### 3.2. Análise do Código

Os principais elementos do código são:

- `from pynput import keyboard`: importa o módulo responsável por trabalhar com eventos de teclado.
- `IGNORAR`: reúne teclas modificadoras e outras teclas que o programa pretende não registrar.
- `on_press(key)`: função chamada quando ocorre um pressionamento de tecla. O código original tenta distinguir caracteres comuns de teclas especiais.
- Abertura de `log.txt`: o código utiliza o modo de acréscimo para adicionar informações ao arquivo, em vez de substituir seu conteúdo.
- `keyboard.Listener`: cria o ouvinte de eventos e mantém o programa aguardando novas entradas.

A análise desse código permite compreender a estrutura baseada em eventos: em vez de consultar o teclado continuamente, o programa aguarda que a biblioteca informe quando uma tecla é pressionada.

### 3.3. Conceitos aprendidos

**Programação orientada a eventos:** o programa reage a eventos comunicados pela biblioteca, como o pressionamento de uma tecla.

**Bibliotecas externas:** `pynput` oferece recursos que não fazem parte diretamente da biblioteca padrão do Python. Para utilizá-la, é necessário instalá-la no ambiente apropriado.

**Exceções:** `try` e `except` permitem tratar situações em que determinado atributo não está disponível, como pode ocorrer com teclas especiais.

**Conjuntos (`set`):** a estrutura usada em `IGNORAR` reúne valores sem duplicação e permite verificar se uma tecla pertence ao grupo.

**Persistência em arquivo:** abrir um arquivo no modo de acréscimo permite adicionar novos registros ao conteúdo já existente.

## 4. Comparação entre os dois códigos

Os códigos estudados tratam de aspectos diferentes, mas ambos demonstram como recursos legítimos de programação podem ser utilizados de maneira prejudicial quando não há autorização.

| Aspecto | Código de ransomware | Código de keylogger |
|---|---|---|
| Recurso principal | Criptografia e manipulação de arquivos | Eventos de teclado |
| Biblioteca ou módulo | `cryptography` e `os` | `pynput` |
| Dado envolvido | Arquivos armazenados | Informações inseridas pelo teclado |
| Risco central | Perda de acesso ou indisponibilidade de dados | Exposição de informações privadas |
| Aprendizado técnico | Funções, arquivos, bytes e criptografia | Eventos, exceções, conjuntos e arquivos |
| Medida defensiva | Backups, permissões e proteção de endpoints | Controle de programas, permissões e proteção de endpoints |

O ransomware afeta principalmente a disponibilidade dos dados, enquanto o keylogger ameaça a confidencialidade das informações. Essa comparação ajuda a relacionar os códigos aos princípios fundamentais da segurança da informação: confidencialidade, integridade e disponibilidade.

## 5. Dificuldades encontradas e aprendizados

Durante o estudo e os testes, surgiram dúvidas relacionadas à instalação de bibliotecas, à execução de arquivos Python e à escrita correta de comandos e identificadores. A utilização de `python -m pip` foi uma alternativa para executar o instalador de pacotes quando o comando `pip` não estava disponível diretamente no terminal.

Também foi necessário observar detalhes da linguagem Python, como letras maiúsculas e minúsculas em nomes de classes, a escrita correta de imports, o uso de aspas em modos de abertura de arquivos e a correspondência entre parâmetros e variáveis utilizadas dentro das funções.

Essas dificuldades demonstraram que pequenos erros de sintaxe ou de referência podem impedir a execução de um programa. Além disso, a análise mostrou que fazer um programa funcionar não é o único critério de qualidade: é necessário avaliar o impacto de sua execução, limitar permissões e garantir que os testes não coloquem dados reais em risco.

## 6. Medidas gerais de proteção

Com base nos conceitos estudados, algumas medidas importantes são:

1. Manter o sistema operacional e os aplicativos atualizados.
2. Utilizar soluções de segurança confiáveis e manter a proteção ativa.
3. Fazer backups regulares e testar a restauração dos arquivos.
4. Evitar executar arquivos recebidos de fontes desconhecidas.
5. Utilizar contas com permissões limitadas para atividades cotidianas.
6. Observar programas desconhecidos que iniciam junto com o sistema.
7. Não inserir senhas ou dados pessoais em ambientes de teste.
8. Realizar experimentos somente em máquinas virtuais ou pastas isoladas, com arquivos descartáveis e autorização.

## 7. Conclusão

A análise dos dois códigos permitiu estudar conceitos importantes de Python e segurança da informação. No exemplo de ransomware, foram observados o uso de criptografia simétrica, a leitura e gravação de arquivos, a geração e o armazenamento de chaves e a navegação por diretórios. No exemplo de keylogger, foram estudados o tratamento de eventos de teclado, o uso de bibliotecas externas, conjuntos, exceções e gravação em arquivos.

O principal aprendizado foi compreender que conhecimentos técnicos podem ter aplicações legítimas ou maliciosas. A criptografia pode proteger dados, mas também pode ser abusada para impedir o acesso a arquivos. Da mesma forma, o monitoramento de eventos pode ser útil em testes controlados, mas registrar o que uma pessoa digita sem consentimento representa uma violação de privacidade.

Por isso, o desenvolvimento de software deve considerar segurança, autorização, privacidade e prevenção desde o início. O estudo desses exemplos contribuiu para reconhecer riscos e compreender a importância de utilizar a programação de forma ética e responsável.
