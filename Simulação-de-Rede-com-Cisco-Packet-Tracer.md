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

# Introdução

Neste wiki, documentarei o projeto de simulação de rede realizado como parte da disciplina de Redes de Computadores I do curso de Ciência da Computação do Instituto Federal do Maranhão. O projeto, orientado pelo professor [Paulo Henrique](https://github.com/agenteph), tem como objetivo proporcionar uma experiência prática na configuração e gerenciamento de uma rede de computadores. Utilizando o software Cisco Packet Tracer, terei a oportunidade de aplicar os conceitos aprendidos na disciplina de Redes de Computadores I.

# Parte 1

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

## Requisitos da Rede

- 25 PCs Windows com uma placa de rede para conexão Gigabit Ethernet (PT-HOST-NM-1CGE).
- 3 Switches com no mínimo 10 portas para conexão Gigabit Ethernet (PT-SWITCH-NM-1CGE).
- 2 Hubs com no mínimo 4 portas para conexão Gigabit Ethernet (PT-REPEATER-NM-1CGE).
- 1 Roteador com no mínimo três placas de rede para conexão Gigabit Ethernet (PT-ROUTER-NM-1CGE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FGE).

Todos os dispositivos na rede foram selecionados ou modificados para trabalharem no padrão Gigabit Ethernet, pois desejamos uma comunicação veloz.

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/dispositivos.png" alt="Dispositivos da rede" />

## Configuração dos Dispositivos

A topologia da rede foi baseada no modelo estrela em que os switches funcionaram como ponto centralizador de cada grupo de classe. Os equipamentos foram organizados e interligados via cabo direto.

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/topologia.png" alt="Topologia da rede" />

Os computadores na rede de classe A foram configurados para a rede 10.0.0.0/24, com os IPs de 10.0.0.2 a 10.0.0.11:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-a.png" alt="Endereçamento da rede de classe A" />

Os computadores na rede de classe B foram configurados para a rede 172.16.0.0/24, com os IPs de 172.16.0.2 a 172.16.0.11:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-b.png" alt="Endereçamento da rede de classe B" />

Os computadores na rede de classe C foram configurados para a rede 192.168.10.0/24, com os IPs de 192.168.10.2 a 192.168.10.6:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-c.png" alt="Endereçamento da rede de classe C" />

Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, de acordo com a seguinte configuração.

- Configuração do roteador para a rede de classe A
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/gateway-classe-a.png" alt="Configuração do roteador para a rede de classe A" />

- Configuração do roteador para a rede de classe B
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/gateway-classe-b.png" alt="Configuração do roteador para a rede de classe B" />

- Configuração do roteador para a rede de classe C
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/gateway-classe-c.png" alt="Configuração do roteador para a rede de classe C" />

## Testes e Validação

O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.0.0.2 para os computadores das redes de classe A, B e C. Os resultados desses teste são mostrados abaixo:

- Resultado do ping nos computadores da rede de classe A
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping1.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping3.png" alt="Teste de conexão com o comando ping" />

- Resultado do ping nos computadores da rede de classe B
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping4.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping5.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping6.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping7.png" alt="Teste de conexão com o comando ping" />

- Resultado do ping nos computadores da rede de classe C
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping8.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping9.png" alt="Teste de conexão com o comando ping" />

No modo simulação do Packet Tracer: <br>
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador1.gif" alt="Teste de conexão com o modo simulação" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador2.gif" alt="Teste de conexão com o modo simulação" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador3.gif" alt="Teste de conexão com o modo simulação" />

## Resultados e Conclusões

Os testes de ping mostraram que a rede é robusta e eficiente, sem perda de dados. O tempo de resposta médio foi baixo, indicando uma comunicação rápida e estável entre os dispositivos.

O desempenho consistente em todos os testes confirma que a topologia da rede foi configurada corretamente e que os endereços IP e as configurações de roteamento foram implementados corretamente.

## Anexos

[Arquivo do Projeto - Parte 1](https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/projeto-rede-parte1.pkt)

# Parte 2

Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem filiais! E novamente o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

Tome nota:

- Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.
- Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).
- Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.
- Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).
- Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.

## Requisitos da Rede

- 15 PCs Windows com uma placa de rede para conexão Gigabit Ethernet (PT-HOST-NM-1CGE).
- 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi).
- 2 Switch com no mínimo 8 portas para conexão Gigabit Ethernet (PT-SWITCH-NM-1CGE).
- 2 Access Point com uma porta para conexão Gigabit Ethernet (PT-REPEATER-NM-1CGE).
- 1 Roteador com no mínimo quatro placas de rede para conexão Gigabit Ethernet (PT-ROUTER-NM-1CGE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FFE).

Observe novamente que todos os dispositivos na rede foram selecionados ou modificados para trabalharem no padrão Gigabit Ethernet.

<img height="300" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/dispositivos-2.png" alt="Dispositivos da rede do novo prédio" />

## Configuração dos Dispositivos

A topologia da rede foi modelada seguindo o padrão estrela, onde os switches e os wireless routers desempenharam o papel de pontos centralizadores para cada grupo de classes. Os PCs foram organizados e interligados via cabo direto enquanto os notebooks utilizaram o Wi-Fi, conforme decidido pelo proprietário da empresa EHNOIS.

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/topologia-2.png" alt="Topologia da rede do novo prédio" />

Os computadores (PC) na rede de classe A foram configurados para a rede 10.0.1.0/24, com os IPs de 10.0.1.3 a 10.0.1.17:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-a-2.png" alt="Endereçamento da rede de classe A do novo prédio" />

Para os notebooks, de classe B, duas redes foram criadas: 172.16.1.0/24 para a sala de reunião 1 e a rede 172.17.1.0/24 para a sala de reunião 2. Veja um exemplo de configuração de IP em cada uma das redes:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-b1-2.png" alt="Endereçamento da rede de classe B" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-b2-2.png" alt="Endereçamento da rede de classe B" />

A autenticação dos notebooks nessas redes deu-se pela configuração dos wireless routers, sendo um deles destinado para cada sala de reunião. Na sala 1, a configuração foi:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/wireless-sala-1-2.png" alt="Configuração de wireless router" />

Já na sala de reunião 2, temos:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/wireless-sala-2-2.png" alt="Configuração de wireless router" />

A fim de interconectar as três redes, foi usado um roteador, designado para operar como gateway. Cada rede se conecta a uma porta específica no roteador, seguindo a configuração a seguir:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router1-2.png" alt="Configuração do roteador do novo prédio" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router2-2.png" alt="Configuração do roteador do novo prédio" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router3-2.png" alt="Configuração do roteador do novo prédio" />

### Conectando a filial à Internet e à Matrix

A interligação da filial com o meio externo ocorreu através da configuração de IP entre ela e o provedor de internet. Portanto a placa de rede conectada ao provedor ficou assim:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router4-2.png" alt="Configuração do roteador do novo prédio" />

E na placa de rede do roteador do provedor conectada a filial:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router-provedor1-2.png" alt="Configuração do roteador do novo prédio" />

A interligação da matrix com o meio externo ocorreu através da configuração de IP entre ela e o provedor de internet. Portanto a placa de rede conectada ao provedor ficou assim:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router5-2.png" alt="Configuração do roteador do novo prédio" />

E na placa de rede do roteador do provedor conectada a matrix:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router-provedor2-2.png" alt="Configuração do roteador do novo prédio" />

Para permitir a comunicação entre a matrix e a filial, é preciso adicionar as rotas no roteador da matrix, da filial e do provedor.

- Na matrix
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rotas1-2.png" alt="Configuração das rotas na matrix" />

- Na filial
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rotas2-2.png" alt="Configuração das rotas no novo prédio" />

- No provedor
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rotas3-2.png" alt="Configuração das rotas no provedor" />

## Testes e Validação

Assim como na primeira parte deste projeto o comando ping foi utilizado para testar a comunicação entre os computadores assim como o modo de simulação do próprio Packet Tracer. Foi utilizada a máquina 10.0.1.6 (PC D1 do Prédio 2) para testar a conexão com as máquinas na rede da filial e com uma máquina do prédio principal. Os resultados desses teste são mostrados abaixo:

- Teste com os computadores do novo prédio
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping1-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping2-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping3-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping4-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping5-2.png" alt="Teste de conexão com o comando ping" />

- Teste com os notebooks do novo prédio
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping6-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping7-2.png" alt="Teste de conexão com o comando ping" />

- Teste com um host do prédio principal
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping8-2.png" alt="Teste de conexão com o comando ping" />

#### No modo simulação do Packet Tracer:
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador1-2.gif" alt="Teste de conexão com o modo simulação" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador2-2.gif" alt="Teste de conexão com o modo simulação" />

## Resultados e Conclusões

Os testes mostraram que a configuração das duas redes está funcionando bem. Não houve perda de dados e o tempo de resposta foi sempre rápido. Isso significa que a configuração de roteamento e interconexão entre as redes foi feita corretamente. O único problema foi que eu não consegui fazer com que os notebooks do novo prédio se conectem com os demais hosts da rede.

O fato de as redes diferentes estarem funcionando sem muitos problemas mostra que a simulação e configuração realizadas foram eficazes. Isso também foi uma experiência prática valiosa.

O projeto final ficou assim:
<img width="800" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/projeto-final.png" alt="Projeto final" />

# Anexos

[Arquivo do Projeto - Parte 1](https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/projeto-rede-parte1.pkt)<br>
[Arquivo do Projeto - Parte 2](https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/projeto-rede-parte2.pkt)