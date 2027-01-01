# Jogando com amigos (Co-op)

> [!NOTE]
> **Se estiver tendo dificuldades, me avisem que eu faço um tutorial bem mais detalhado com imagens.**
>
> Lembrando que este modo co-op tem como fim **apenas testes e verificação de bugs e inconsistências**, visando o lançamento na **Steam**.

Até 4 pessoas no mesmo mundo. Uma é o **host** (o dono da sala) e as outras entram na sala dele.

## 1. Baixar o jogo (todos)
1. Baixe o **EngenheiroZ-Launcher.exe** em [Releases](https://github.com/DanielSalazarJr/projeto-engenheiro-z-alfa/releases) → **Assets** e coloque numa pasta só dele (ex.: `C:\Jogos\EngenheiroZ\`).
2. Abra o launcher. Na primeira vez ele baixa o jogo; depois ele procura atualizações sozinho.
3. Antes de jogar junto, **todos abrem pelo launcher** e deixam atualizar, para ficarem na mesma versão.

## 2. Ligar os computadores com o ZeroTier (só na primeira vez)
O ZeroTier é um programa gratuito que faz os computadores se enxergarem pela internet.

**Quem vai ser o host:**
1. Crie uma conta no site do ZeroTier e crie **uma** rede.
2. Copie o **ID da rede** e mande para os amigos.

**Todos (o host também):**
1. Instale o ZeroTier e entre na rede com esse ID. Se o Windows pedir permissão, permita.
2. Nas configurações de rede do Windows, deixe a rede do ZeroTier como **Privada**.

**O host, de novo:**
1. No site, na página da rede, **autorize cada aparelho** que aparecer. Sem isso ninguém se conecta.
2. No firewall, libere a porta **UDP 24565** (entrada). Se o seu antivírus tem firewall próprio (o Norton, por exemplo), libere nele.

## 3. Jogar
**Host:**
1. Entre no jogo.
2. Aperte **F4** e clique em **Hospedar sala**.
3. Copie o seu IP que começa com `10.` e mande para os amigos.
4. Deixe o jogo aberto: se você sair, a sala acaba.

**Amigos:**
1. Entre no jogo.
2. Aperte **F4**, cole o IP do host e clique em **Entrar**.

No mapa (**M**) e no minimapa, o **pino azul** mostra onde estão os outros.

## 4. Não conectou?
Tente nesta ordem:
1. O host está com a sala aberta?
2. O IP digitado é o do host e começa com `10.`?
3. O host autorizou o seu computador na rede do ZeroTier?
4. A rede do ZeroTier está como **Privada** nos dois computadores?
5. O host liberou a porta **UDP 24565** no firewall e no antivírus?
6. Teste no Prompt de Comando: `ping IP_DO_HOST`. Se aparecer "Esgotado o tempo", o problema está na rede, no firewall ou no antivírus, não no jogo.
7. Os dois abriram o jogo pelo launcher, já atualizado?

## 5. O que vale saber nesta versão
- Vocês se veem, abrem portas, dividem o que há nos móveis e enfrentam os mesmos zumbis.
- As **missões** são de cada um: o progresso de um não passa para o outro.
- A **experiência e o que os zumbis deixam** vão para o host.
- **Construções, veículos e cavalo** ainda não aparecem para os outros, e também não o saque de carros, corpos e peças no chão.
- Ainda não dá para **reanimar** um amigo caído.
