# Avalia-o-06-Pr-tica-de-Simula-o-de-Ambiente-Hier-rquico-Configura-es-de-VLANs-tipo-Acesso

## 1. Introdução

Este projeto tem como objetivo configurar duas VLANs (Virtual Local Area Networks) nos switches da camada de acesso de uma rede hierárquica simulada no Cisco Packet Tracer.

A atividade consiste em segmentar logicamente os dispositivos da rede, separando computadores e notebooks em duas VLANs distintas.

A configuração foi realizada nos switches da camada de acesso, respeitando o padrão de portas estabelecido na atividade.

## 2. Objetivo da atividade

Configurar duas VLANs nos switches da camada de acesso:

- **VLAN 10 – ALUNOS:** destinada aos computadores, conectados às portas ímpares.
- **VLAN 20 – VISITANTES:** destinada aos notebooks, conectados às portas pares.

A atividade também envolve a identificação das interfaces, aplicação dos comandos Cisco IOS e verificação das configurações realizadas.

## 3. Topologia da rede

A rede utilizada possui uma estrutura hierárquica, organizada em camadas.

A topologia é composta por:

- 1 roteador Cisco 2811;
- 2 switches da camada Core;
- 2 switches da camada de Distribuição;
- 4 switches da camada de Acesso;
- 4 computadores;
- 4 notebooks;
- 1 servidor.

### Organização dos equipamentos

| Camada | Equipamentos |
|---|---|
| Core | CORE1 e CORE2 |
| Distribuição | DIST1 e DIST2 |
| Acesso | ACESSO0, ACESSO1, ACESSO2 e ACESSO3 |

Os dispositivos finais estão conectados aos switches da camada de acesso.

## 4. Identificação das VLANs

Foram criadas duas VLANs para realizar a separação lógica dos dispositivos.

| ID da VLAN | Nome | Dispositivos associados |
|---|---|---|
| 10 | ALUNOS | Computadores (PCs) |
| 20 | VISITANTES | Notebooks (Laptops) |

### Finalidade das VLANs

**VLAN 10 – ALUNOS**

Agrupa os computadores da rede, permitindo que eles pertençam ao mesmo segmento lógico.

**VLAN 20 – VISITANTES**

Agrupa os notebooks, mantendo-os separados logicamente dos computadores.

## 5. Mapeamento das portas de acesso

Conforme a regra estabelecida na atividade, as portas ímpares são destinadas aos computadores e as portas pares aos notebooks.

Na topologia utilizada, foram identificadas as seguintes interfaces:

| Switch | Dispositivo | Interface | VLAN |
|---|---|---|---|
| ACESSO0 | PC0 | Fa0/3 | 10 – ALUNOS |
| ACESSO0 | Laptop0 | Fa0/2 | 20 – VISITANTES |
| ACESSO1 | PC1 | Fa0/3 | 10 – ALUNOS |
| ACESSO1 | Laptop1 | Fa0/2 | 20 – VISITANTES |
| ACESSO2 | PC2 | Fa0/3 | 10 – ALUNOS |
| ACESSO2 | Laptop2 | Fa0/2 | 20 – VISITANTES |
| ACESSO3 | PC3 | Fa0/3 | 10 – ALUNOS |
| ACESSO3 | Laptop3 | Fa0/2 | 20 – VISITANTES |

**Importante:** as portas utilizadas para interligar os switches não fazem parte desta etapa da atividade e foram preservadas para uma configuração futura.

## 6. Configuração das VLANs

A configuração foi realizada individualmente em cada switch da camada de acesso, utilizando a interface CLI (Command Line Interface).

### 6.1. Acessando o modo de configuração

```bash
enable
configure terminal
```

### 6.2. Criando a VLAN 10 – ALUNOS

```bash
vlan 10
name ALUNOS
exit
```

### 6.3. Criando a VLAN 20 – VISITANTES

```bash
vlan 20
name VISITANTES
exit
```

Esses comandos criam as duas VLANs e definem seus respectivos nomes.

## 7. Configuração das portas de acesso

Após a criação das VLANs, foram configuradas as interfaces físicas conectadas aos dispositivos finais.

### 7.1. Configurando a porta do computador – VLAN 10

A interface Fa0/3 foi destinada aos computadores.

```bash
interface fastEthernet 0/3
switchport mode access
switchport access vlan 10
no shutdown
exit
```

**Descrição dos comandos:**

- `interface fastEthernet 0/3`: seleciona a interface Fa0/3.
- `switchport mode access`: configura a interface como porta de acesso.
- `switchport access vlan 10`: associa a interface à VLAN 10.
- `no shutdown`: habilita administrativamente a interface.
- `exit`: retorna ao modo de configuração anterior.

### 7.2. Configurando a porta do notebook – VLAN 20

A interface Fa0/2 foi destinada aos notebooks.

```bash
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
no shutdown
exit
```

**Descrição dos comandos:**

- `interface fastEthernet 0/2`: seleciona a interface Fa0/2.
- `switchport mode access`: configura a interface como porta de acesso.
- `switchport access vlan 20`: associa a interface à VLAN 20.
- `no shutdown`: habilita administrativamente a interface.
- `exit`: retorna ao modo de configuração anterior.

O procedimento foi repetido nos quatro switches de acesso.

## 8. Verificação das VLANs

Após realizar as configurações, foi utilizado o comando abaixo para verificar a criação das VLANs e a associação das portas.

```bash
end
show vlan brief
```

O resultado apresentado no switch confirmou:

| VLAN | Nome | Status | Porta associada |
|---|---|---|---|
| 10 | ALUNOS | Active | Fa0/3 |
| 20 | VISITANTES | Active | Fa0/2 |

As portas Fa0/3 e Fa0/2 foram identificadas nas VLANs correspondentes.

Também foi possível observar que as demais interfaces permaneceram na VLAN 1, incluindo as portas destinadas às interligações, conforme o escopo da atividade.

### Outros comandos de verificação

Para verificar uma interface específica:

```bash
show interfaces fastEthernet 0/3 switchport
```

Para consultar a configuração atual do equipamento:

```bash
show running-config
```

## 9. Endereçamento IP dos dispositivos

Os dispositivos finais foram configurados com endereços IPv4 estáticos.

A máscara de sub-rede utilizada foi `255.255.255.0`.

| Dispositivo | Endereço IPv4 | Máscara |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| Laptop0 | 192.168.1.2 | 255.255.255.0 |
| PC1 | 192.168.1.3 | 255.255.255.0 |
| Laptop1 | 192.168.1.4 | 255.255.255.0 |
| PC2 | 192.168.1.5 | 255.255.255.0 |
| Laptop2 | 192.168.1.6 | 255.255.255.0 |
| PC3 | 192.168.1.7 | 255.255.255.0 |
| Laptop3 | 192.168.1.8 | 255.255.255.0 |

Os endereços foram identificados nas configurações dos dispositivos no Cisco Packet Tracer.

**Observação:** os endereços IP identificados na simulação pertencem à rede `192.168.1.0/24`. O gateway padrão apresentado nos computadores e notebooks estava configurado como `0.0.0.0`.

## 10. Testes de conectividade

Foram realizados testes utilizando o comando `ping` no Prompt de Comando dos dispositivos finais.

Exemplo de teste entre computadores:

```bash
ping 192.168.1.3
```

O comando foi executado no PC0 para verificar a comunicação com o PC1.

### Resultado observado

O teste apresentou a mensagem:

```text
Request timed out.
```

Isso indica que não houve resposta do dispositivo de destino.

Como os dispositivos estão conectados a switches de acesso diferentes e os enlaces de interligação entre switches não fazem parte do escopo desta etapa, não foi possível confirmar a conectividade entre eles.

A configuração de portas de acesso, isoladamente, não garante a comunicação entre dispositivos localizados em switches diferentes.

Além disso, a comunicação entre VLANs distintas depende de roteamento entre VLANs.

Portanto, os testes de conectividade ficaram pendentes de validação após as configurações das próximas etapas da atividade.

## 11. Salvamento das configurações

Para salvar as configurações realizadas e evitar que sejam perdidas após reiniciar os equipamentos, deve ser executado o comando abaixo em cada switch:

```bash
copy running-config startup-config
```

Esse comando copia a configuração atual para a configuração de inicialização do equipamento.

## 12. Conclusão

A atividade permitiu colocar em prática os conceitos de segmentação lógica de redes utilizando VLANs em uma topologia hierárquica no Cisco Packet Tracer.

Foram criadas duas VLANs:

- VLAN 10 – ALUNOS;
- VLAN 20 – VISITANTES.

As portas de acesso foram configuradas conforme o padrão solicitado, utilizando a interface Fa0/3 para computadores e Fa0/2 para notebooks.

A verificação por meio do comando `show vlan brief` confirmou a associação das interfaces às respectivas VLANs.

Os testes de conectividade entre dispositivos de switches diferentes apresentaram `Request timed out`, permanecendo pendentes de validação após a configuração dos enlaces de interligação e dos recursos necessários à comunicação entre segmentos.

A atividade contribuiu para o aprendizado sobre configuração de VLANs, gerenciamento de interfaces, segmentação de redes e utilização de comandos Cisco IOS.
