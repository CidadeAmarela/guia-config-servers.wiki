(procedimento aprovado parcialmente, ver **ressalvas**)

Planilhas ou formulários simples de controle do acesso (segurança) e controle das horas de serviços prestados por pessoal técnico, da infraestrutura CidadeAmarela.

* **cidAmarela-HostAdmin**: registra ou confirma uso de IP (em dias e horários listados) por parte do técnico responsável. Pode ser um registro de amostragem, e sincronizado com Web-service (APP) da DigitalOcean.
 
* **cidAmarela-RHponto**: "livro de ponto" das horas de trabalho realizadas, principalmente aquelas fazendo uso de conexões seguras do tipo SSH ou com login no site DigitalOcean.

Podem ser independentes ou agregados numa só interface.

Objetivos dos dados ou metadados, sistemáticos ou amostrais obtidos:

* monitorar uso por questões de segurança;
* monitorar as horas trabalhadas (para fins de transparência e auditoria dos recursos humanos);
* dispor de dados para avaliar custo/beneficio nos diversos serviços técnicos prestados.

## Modo de operação 

Além da [obrigação de uso recursos de autenticação seguros fixados pela ESPEC1](https://github.com/CidadeAmarela/guia-config-servers/blob/master/SPEC1_requisitosGerais.md), cada técnico administrador (usuário DigitalOcean de conta em Droplet da CidadeAmarela)  deve documentar para o Conselho Gestor:
* a máquina (endereço MAC) 
* os locais de uso com respectiva indicação de fornecedor de banda internet (ex. casa NET Virtua, escritório VIVO)

preencher os dados acima, confirmando horários e IPs em que esteve conectado.

-------

## Ressalvas 

O presente procedimento encontra-se **em revisão** devido às seguintes ressalvas apresentadas:

 1. pode ser um "tiro no pé" documentar, mesmo que "sigilosamente", como o hacker deve simular um usuário válido.

 2. como registro de horas "por amostragem", se não for sistemático pode ser inútil, se for sistemático pode representar burocracia desnecessária e eventual duplicidade de dados... Convém integrar com outros procedimentos e recursos de monitoramento.

