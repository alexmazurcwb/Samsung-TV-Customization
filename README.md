# Samsung TV Customization

[English](#english) | [Português](#português)

## English

This guide sets up Apps2Samsung, Vetro, TV-Store, Nuvio and APL Launcher on a Samsung Tizen TV. Menu names and compatibility vary by model and firmware.

### Before you start

- Use a TV you own or are authorized to manage, a Windows PC or Mac, and a **trusted local network** shared by the TV and computer. Older Orsay TVs are not supported. Check [Vetro compatibility](https://github.com/andrearicci93/vetro#compatibility) and each app's Tizen requirements.
- Vetro uses root access to manage the TV. Review its [installation guide](https://github.com/andrearicci93/vetro/blob/main/app/docs/INSTALLATION.md) and risks before proceeding; a successful install does not guarantee root works on every model. Its dashboard uses HTTP: do not expose it to the Internet.
- Keep your signing certificate safe: Samsung requires the same author certificate for updates. A Samsung account may be needed to create it.

### 1. Install Apps2Samsung and enable Developer Mode

1. Download [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases): on Windows, use the Windows x64 ZIP or `winget install Apps2Samsung.Apps2Samsung`; on a Mac, use the DMG for Apple silicon or Intel. Install or extract it and open the app.
2. On the TV, open **Apps**, enter `12345` with the remote (use the on-screen number pad if needed), and enable **Developer Mode**. On Tizen 10, open **App Settings** inside Apps before entering the code.
3. Set **Host PC IP** to the local IP of the computer running Apps2Samsung, not the TV's IP. Apps2Samsung's **Fix Developer Mode** guide shows the address. Restart the TV fully by holding Power until the logo appears, or unplugging it for 30 seconds; standby is not a restart.
4. Open Apps2Samsung, select the TV and follow the prompts. On the first install, sign in to Samsung if asked to create a certificate. See the [Developer Mode FAQ](https://github.com/Apps2Samsung/Apps2Samsung/wiki/FAQ#-how-to-enable-developer-mode-on-your-tv) if the TV is not found.

### 2. Install Vetro and TV-Store

1. In Apps2Samsung's catalog, find **Vetro** under Tools and install it. Confirm the root warning after reviewing it. Open Vetro once on the TV.
2. While **Host PC IP** still points to the computer, install **TV-Store** from the Apps2Samsung catalog and open it on the TV.
3. **Required: arm TV-Store before changing Host PC IP.** In Apps2Samsung 3.0 or newer, select the TV, open its **Toolbox**, and choose **Arm TV-Store**. This transfers the computer's signing profiles to the TV; wait for the TV-Store screen to turn green. Without arming, TV-Store cannot sign and install or update apps on its own.
4. On the TV, open Apps and enter `12345` again. Keep Developer Mode enabled, change **Host PC IP** to `127.0.0.1`, and fully restart the TV. This lets Vetro and TV-Store connect to the TV itself.
5. Wait for startup, then open the address shown by Vetro on the TV in a browser on the same network (normally `http://<TV-IP>:8099`). Confirm **Root agent: connected**. If it is not connected, allow startup time and consult [Vetro troubleshooting](https://github.com/andrearicci93/vetro/blob/main/app/docs/INSTALLATION.md#if-the-dashboard-says-the-root-agent-is-not-connected).

After switching to loopback, direct PC installation no longer works. To continue using Apps2Samsung, open TV-Store on the TV and enable **Settings → Connect from Apps2Samsung**; keep TV-Store open during the install. See the [TV-Store setup guide](https://github.com/Apps2Samsung/TV-Store#setting-it-up).

### 3. Install Nuvio

On the TV, open **TV-Store**, find **Nuvio** in the catalog, select a variant compatible with your Tizen version, and choose **Install**. Open it from the TV's Apps row after installation and follow its setup prompts. If a variant says it needs a newer Tizen version, choose a compatible one instead.

### 4. Install and configure APL Launcher

1. With TV-Store's relay enabled and open, find **APL Launcher** in Apps2Samsung and install the variant for your TV. Alternatively, download the appropriate `.wgt` from the [upstream releases](https://github.com/Knikt/APL-Launcher/releases), and use **Install a file…** in Apps2Samsung. For Tizen 7 and later, the full package includes APL Overlay; Tizen 6.0/6.5 uses a separate launcher and overlay pair. See the [installation guide](https://github.com/Knikt/APL-Launcher/blob/main/docs/installation.md#alternative-apps2samsung-or-tv-store) for the correct files and limitations.
2. Open APL Launcher on the TV. Select **Settings → Remote and Devices → Set Up the Remote Buttons** to configure Vetro's Home and overlay mappings. If prompted, open Vetro's dashboard on a phone or computer, select **Remapper**, choose the remote and enable **Remote interception**. Press Home to verify it opens the launcher. After a full restart Vetro may take time to start.
3. To customize the layout, hold **OK** on an app and select **Edit Home Screen** or **Change Icon**. Install desired services separately; the launcher does not install them.

The [APL Launcher fork](https://github.com/alexmazurcwb/APL-Launcher) is intended for Apple Music, Globoplay, SBT and Record customizations. The fork currently has no published release; the upstream package above is not a fork build. To use fork changes, build and publish a compatible package from the fork following its [development guide](https://github.com/alexmazurcwb/APL-Launcher/blob/main/docs/development.md#building-and-installing-by-hand), then install that package with Apps2Samsung or TV-Store. Verify which changes are actually present in the selected build.

### 5. Update without a computer

- **Nuvio and other catalog apps:** open TV-Store → **On the TV**, choose **Update** next to an app or **Update all**. The store must be armed and Developer Mode must still point to `127.0.0.1`. Updates depend on a compatible version being in the catalog.
- **Vetro:** with root connected, open its dashboard from a phone on the same network → **Quick settings → General → Software update → Check for update → Update**. The TV's **Update Vetro** tile is also available but is still being tested. Older versions and some upgrades need extra steps; check [supported update paths](https://github.com/andrearicci93/vetro/blob/main/app/docs/UPDATING.md#which-versions-can-update).
- **APL Launcher:** on Samsung it can check automatically; use **Settings → Support → Launcher update** to check, pause or roll back. Automatic updates only update the launcher web content; changes to permissions, loader or overlay can require a package reinstall. The fork's current [`launcher/js/boot.js`](https://github.com/alexmazurcwb/APL-Launcher/blob/main/launcher/js/boot.js) still points to upstream. Do not assume updates will preserve fork changes; pause updates or configure the fork's update source before building. A custom build not in TV-Store's catalog requires a new package to be provided for an update.
- For any app, an author-certificate mismatch can require uninstalling the old copy, **which deletes its data and sign-ins**. Re-arm TV-Store from the device holding the original certificate when possible. See [TV-Store's certificate notes](https://github.com/Apps2Samsung/TV-Store#apps-installed-from-a-phone-or-pc).

## Português

Este guia configura Apps2Samsung, Vetro, TV-Store, Nuvio e APL Launcher em uma TV Samsung com Tizen. Os nomes dos menus e a compatibilidade variam conforme o modelo e o firmware.

### Antes de começar

- Use uma TV que seja sua ou que você esteja autorizado a administrar, um PC Windows ou Mac e uma **rede local confiável** compartilhada pela TV e pelo computador. TVs antigas com Orsay não são compatíveis. Consulte a [compatibilidade do Vetro](https://github.com/andrearicci93/vetro#compatibility) e os requisitos de Tizen de cada app.
- O Vetro usa acesso root para gerenciar a TV. Leia o [guia de instalação](https://github.com/andrearicci93/vetro/blob/main/app/docs/INSTALLATION.md) e avalie os riscos antes de continuar; instalar não garante que o root funcione em todos os modelos. O painel usa HTTP: não o exponha à Internet.
- Guarde seu certificado de assinatura com segurança: a Samsung exige o mesmo certificado de autor para atualizações. Uma conta Samsung pode ser necessária para criá-lo.

### 1. Instale o Apps2Samsung e ative o modo desenvolvedor

1. Baixe o [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases): no Windows, use o ZIP Windows x64 ou `winget install Apps2Samsung.Apps2Samsung`; no Mac, use o DMG para Apple silicon ou Intel. Instale ou extraia e abra o aplicativo.
2. Na TV, abra **Apps**, digite `12345` no controle (use o teclado numérico na tela se necessário) e ative o **modo desenvolvedor**. No Tizen 10, abra **App Settings** dentro de Apps antes de digitar o código.
3. Em **Host PC IP**, informe o IP local do computador que executa o Apps2Samsung, não o IP da TV. O guia **Fix Developer Mode** do Apps2Samsung mostra o endereço. Reinicie completamente a TV segurando Power até aparecer o logo ou tirando-a da tomada por 30 segundos; espera não é reinicialização.
4. Abra o Apps2Samsung, selecione a TV e siga as instruções. Na primeira instalação, entre na conta Samsung se solicitado para criar o certificado. Se a TV não for encontrada, consulte o [FAQ do modo desenvolvedor](https://github.com/Apps2Samsung/Apps2Samsung/wiki/FAQ#-how-to-enable-developer-mode-on-your-tv).

### 2. Instale o Vetro e a TV-Store

1. No catálogo do Apps2Samsung, encontre **Vetro** em Tools e instale-o. Leia e confirme o aviso de root. Abra o Vetro uma vez na TV.
2. Enquanto **Host PC IP** ainda aponta para o computador, instale **TV-Store** pelo catálogo do Apps2Samsung e abra-a na TV.
3. **Obrigatório: prepare a TV-Store antes de alterar o Host PC IP.** No Apps2Samsung 3.0 ou mais recente, selecione a TV, abra sua **Toolbox** e escolha **Arm TV-Store**. Isso transfere os perfis de assinatura do computador para a TV; aguarde até a tela da TV-Store ficar verde. Sem essa preparação, a TV-Store não consegue assinar e instalar ou atualizar apps por conta própria.
4. Na TV, abra Apps e digite `12345` novamente. Mantenha o modo desenvolvedor ativo, altere **Host PC IP** para `127.0.0.1` e reinicie a TV completamente. Isso permite que Vetro e TV-Store se conectem à própria TV.
5. Aguarde a inicialização e abra em um navegador na mesma rede o endereço exibido pelo Vetro na TV (normalmente `http://<IP-DA-TV>:8099`). Confirme **Root agent: connected**. Se não estiver conectado, aguarde e consulte a [solução de problemas do Vetro](https://github.com/andrearicci93/vetro/blob/main/app/docs/INSTALLATION.md#if-the-dashboard-says-the-root-agent-is-not-connected).

Após mudar para loopback, a instalação direta pelo computador deixa de funcionar. Para continuar usando o Apps2Samsung, abra a TV-Store na TV e ative **Settings → Connect from Apps2Samsung**; mantenha a TV-Store aberta durante a instalação. Consulte o [guia de configuração da TV-Store](https://github.com/Apps2Samsung/TV-Store#setting-it-up).

### 3. Instale o Nuvio

Na TV, abra a **TV-Store**, encontre **Nuvio** no catálogo, selecione uma variante compatível com sua versão do Tizen e escolha **Install**. Após a instalação, abra-o na lista de Apps da TV e siga as instruções de configuração. Se uma variante exigir um Tizen mais recente, escolha outra compatível.

### 4. Instale e configure o APL Launcher

1. Com o relay da TV-Store ativado e aberto, encontre **APL Launcher** no Apps2Samsung e instale a variante para sua TV. Outra opção é baixar o `.wgt` adequado nas [versões oficiais](https://github.com/Knikt/APL-Launcher/releases) e usar **Install a file…** no Apps2Samsung. Para Tizen 7 ou superior, o pacote completo inclui o APL Overlay; Tizen 6.0/6.5 usa pacotes separados para launcher e overlay. Consulte o [guia de instalação](https://github.com/Knikt/APL-Launcher/blob/main/docs/installation.md#alternative-apps2samsung-or-tv-store) para escolher os arquivos e conhecer as limitações.
2. Abra o APL Launcher na TV. Selecione **Settings → Remote and Devices → Set Up the Remote Buttons** para configurar no Vetro os mapeamentos de Home e overlay. Se solicitado, abra o painel do Vetro em um celular ou computador, selecione **Remapper**, escolha o controle e ative **Remote interception**. Pressione Home para verificar se o launcher abre. Após uma reinicialização completa, o Vetro pode levar algum tempo para iniciar.
3. Para personalizar o layout, mantenha **OK** pressionado em um app e selecione **Edit Home Screen** ou **Change Icon**. Instale os serviços desejados separadamente; o launcher não os instala.

O [fork do APL Launcher](https://github.com/alexmazurcwb/APL-Launcher) é destinado a personalizações para Apple Music, Globoplay, SBT e Record. Atualmente o fork não tem uma versão publicada; o pacote oficial acima não é uma compilação do fork. Para usar alterações do fork, compile e publique um pacote compatível seguindo o [guia de desenvolvimento](https://github.com/alexmazurcwb/APL-Launcher/blob/main/docs/development.md#building-and-installing-by-hand), e instale esse pacote pelo Apps2Samsung ou TV-Store. Verifique quais alterações estão realmente presentes na compilação escolhida.

### 5. Atualize sem computador

- **Nuvio e outros apps do catálogo:** abra TV-Store → **On the TV**, escolha **Update** ao lado do app ou **Update all**. A loja deve estar preparada com **Arm TV-Store** e o modo desenvolvedor deve continuar apontando para `127.0.0.1`. As atualizações dependem de uma versão compatível estar no catálogo.
- **Vetro:** com o root conectado, abra o painel em um celular na mesma rede → **Quick settings → General → Software update → Check for update → Update**. O bloco **Update Vetro** na TV também está disponível, mas ainda está em teste. Versões antigas e algumas atualizações exigem passos adicionais; consulte os [caminhos de atualização suportados](https://github.com/andrearicci93/vetro/blob/main/app/docs/UPDATING.md#which-versions-can-update).
- **APL Launcher:** na Samsung ele pode verificar atualizações automaticamente; use **Settings → Support → Launcher update** para verificar, pausar ou reverter. A atualização automática altera apenas o conteúdo web do launcher; mudanças em permissões, loader ou overlay podem exigir reinstalação do pacote. O [`launcher/js/boot.js`](https://github.com/alexmazurcwb/APL-Launcher/blob/main/launcher/js/boot.js) atual do fork ainda aponta para o projeto original. Não presuma que atualizações preservarão as alterações do fork; pause as atualizações ou configure a origem do fork antes de compilar. Uma compilação personalizada fora do catálogo da TV-Store exige um novo pacote para atualizar.
- Em qualquer app, uma divergência do certificado de autor pode exigir a desinstalação da cópia anterior, **apagando seus dados e logins**. Quando possível, execute **Arm TV-Store** novamente no dispositivo que possui o certificado original. Consulte as [notas sobre certificados da TV-Store](https://github.com/Apps2Samsung/TV-Store#apps-installed-from-a-phone-or-pc).
