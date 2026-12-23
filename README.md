# Redes VPC no Google Cloud: isolamento e acesso SSH

Laboratório da trilha Associate Cloud Engineer. Montei três VPCs, testei a comunicação entre elas e fechei o acesso SSH público em uma.

## Ambiente

```mermaid
flowchart LR
    subgraph mynetwork
        A[mynet-us-vm<br>us-east1]
        B[mynet-notus-vm<br>asia-southeast1]
    end
    subgraph managementnet
        C[managementnet-us-vm<br>us-east1]
    end
    subgraph privatenet
        D[privatenet-us-vm<br>us-east1]
    end
    A <--> B
```

![Sub-redes](imagens/01-redes-subredes.png)
![Regras de firewall](imagens/02-regras-firewall.png)
![Instâncias](imagens/03-instancias.png)

## Testes de conectividade

Todos os pings partiram da `mynet-us-vm`.

| Destino | Resultado |
|---|---|
| IPs externos das outras três VMs | Responderam |
| IP interno na mesma VPC (Ásia) | Respondeu (~235 ms) |
| IPs internos em outras VPCs | 100% de perda |

Estar na mesma zona não basta: para se comunicar por IP interno, as VMs precisam estar na mesma rede ou em redes conectadas.

![Ping externo](imagens/04-ping-externo.png)
![Ping interno na mesma VPC](imagens/05-ping-interno-ok.png)
![Ping interno entre VPCs](imagens/06-ping-interno-falha.png)

## Correção do SSH exposto

A `mynetwork` já tinha uma regra para SSH via IAP, mas outra liberava a porta 22 para `0.0.0.0/0`. Desativei a regra aberta:

```bash
gcloud compute firewall-rules update mynetwork-allow-ssh --disabled
```

Antes:

![Porta 22 aberta](imagens/07-porta22-aberta.png)

Depois:

![Porta 22 bloqueada](imagens/08-porta22-bloqueada.png)

O acesso pelo IAP continuou funcionando:

![SSH via IAP](imagens/09-ssh-iap.png)

## O que ainda melhoraria

- Fechar SSH e RDP públicos na `managementnet` e na `privatenet`.
- Remover o RDP público da `mynetwork`, já que as VMs são Linux.
- Criar as VMs sem IP externo quando não for necessário.

---

Baseado no lab "Criação e configuração de redes VPC", do Google Skills.
