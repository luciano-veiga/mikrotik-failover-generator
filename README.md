# ⚡ RouterForge NOC

### Gerador visual de configuração MikroTik com failover automático

Demo: https://luciano-veiga.github.io/mikrotik-failover-generator/

Clique em uma porta, escolha a função e copie o script RouterOS 7. Seu link caiu. A rede continua.

## O que faz

- Modelos de roteador com painel desenhado: RB 5 portas, RB760iGS, RB4011, CCR2004 e genérico 10 portas
- Até 3 links WAN com failover recursivo por ping
- PPPoE, DHCP ou IP fixo por link, com VLAN opcional
- Presets de monitoramento: Cloudflare, Google, Quad9, OpenDNS ou personalizado
- Simulador de queda de link
- Bridge LAN com várias portas, DHCP calculado e lista de endereços da LAN
- NAT, firewall, FastTrack, Netwatch e hardening opcional
- QoS na LAN, por link WAN ou nos dois
- Fuso horário escolhível e NTP brasileiro
- Foto real opcional do roteador com marcação de portas
- Download do script em `.rsc` ou `.txt`

Tudo roda no navegador. Nenhum dado é enviado para servidor.

## Como usar

1. Escolha o modelo do roteador.
2. Clique em cada porta e defina WAN 1, WAN 2, WAN 3, LAN ou sem uso.
3. Preencha tipo de conexão, monitoramento e operadora.
4. Confira o script gerado, copie ou baixe o `.rsc`.
5. Teste em bancada, em roteador sem configuração padrão, antes de aplicar.

> Faça backup/export antes de aplicar qualquer script. Revise linha a linha e teste em laboratório ou janela de manutenção.

## Compatibilidade

RouterOS 7.x. Versões 6 podem exigir ajustes.

## Versão anterior

A versão original tema WinBox foi arquivada em repositório privado do autor.

Desenvolvido por **Luciano Veiga**. Redes inteligentes. Pessoas conectadas.
