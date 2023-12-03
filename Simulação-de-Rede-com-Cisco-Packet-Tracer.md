<div align="center">
<div style="display: flex;">
  <img height="200" src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" alt="Logo do IFMA" />
  <table>
    <tr><td>Instituto Federal de Educação, Ciência e Tecnologia do Maranhão</td></tr>
    <tr><td>Curso: Ciência da Computação</td></tr>
    <tr><td>Turma: BCC-VI</td></tr>
    <tr><td>Disciplina: Redes de Computadores I</td></tr>
    <tr><td>Professor: <a href="https://github.com/agenteph">Paulo Henrique S. Barbosa</a></td></tr>
    <tr><td>Aluno: Adrian Mouzinho de Brito</td></tr>
  </table>
</div>
</div>

## Introdução

Neste wiki, documentarei o projeto de simulação de rede realizado como parte da disciplina de Redes de Computadores I do curso de Ciência da Computação do Instituto Federal do Maranhão. O projeto, conduzido por mim sob a orientação do professor [Paulo Henrique](https://github.com/agenteph), tem como objetivo proporcionar uma experiência prática na configuração e gerenciamento de uma rede de computadores. Utilizando o software Cisco Packet Tracer, terei a oportunidade de aplicar os conceitos aprendidos na disciplina de Redes de Computadores I.

## Parte 1

Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede! 

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

Notas importantes que devem ser tomadas:
- Quais os equipamentos necessários?
- Qual o tipo de cabo que deve ser usado para este tipo de rede?
- Qual sistema operacional as máquinas utilizarão?
- Qual a configuração de rede que cada máquina deve possuir?

Tome nota:
1. A rede deverá ter endereços LAN das três classes: 
  - Rede 1: 10 computadores de classe A; 
  - Rede 2: 10 computadores de classe B; 
  - Rede 3: 5 computadores de classe C.
2. Interligar as redes com 2 HUB's e 3 Switch's;
3. Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado);
4. Entre em modo simulação, realize os testes de Ping entre todos os computadores e descrever os resultados.

### Requisitos da Rede

- 25 PCs Windows com uma placa de rede para conexão Gigabit Ethernet (PT-HOST-NM-1CGE).
- 3 Switches com no mínimo 10 portas para conexão Gigabit Ethernet (PT-SWITCH-NM-1CGE).
- 2 Hubs com no mínimo 4 portas para conexão Gigabit Ethernet (PT-REPEATER-NM-1CGE).
- 1 Roteador com no mínimo três placas de rede para conexão Gigabit Ethernet (PT-ROUTER-NM-1CGE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FGE).

Todos os dispositivos na rede foram selecionados ou modificados para trabalharem no padrão Gigabit Ethernet, pois desejamos uma comunicação veloz.

<img height="300" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/dispositivos.png" alt="Dispositivos da rede" />