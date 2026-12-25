# Transferência de arquivos com sockets em Python

> Clientes e servidores em Python, sobre TCP e sobre UDP com confirmação de recebimento, para pedir arquivos pela rede.

<p align="center">
  <img alt="Janelas do servidor DNS, do servidor de arquivos e do cliente, com a lista de arquivos do servidor" src="./transferencia.png" width="100%">
</p>

<p align="center">
  <img alt="Telas iniciais de configuração de porta, IP e nome" src="./configuracao.png" width="100%">
</p>

## O que dá para fazer

- Registrar um servidor de arquivos por nome em um servidor DNS feito no projeto.
- Descobrir o IP e a porta do servidor a partir desse nome.
- Pedir um arquivo ao servidor ou, na versão em UDP, uma pasta inteira.
- Listar os arquivos disponíveis no servidor.
- Testar os exemplos à parte: chat por TCP, chat por UDP e envio de pasta por UDP.

## Como foi feito

- Python com o módulo `socket`.
- Versão em UDP que envia os arquivos em blocos, espera um ACK antes do próximo e repete o envio quando a resposta não chega.
- Interface gráfica em Tkinter para o cliente, o servidor e o DNS da versão em UDP.
- Versão em TCP usada pelo terminal.

## Contexto

Projeto da disciplina IF678, semestre 2019.2.

[Ver o código no GitHub](https://github.com/JDaniloC/Projeto-IF678-2019.2)
