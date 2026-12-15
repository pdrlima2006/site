# PE Browser — pré-visualização da interface

Site estático (HTML/CSS/JS puro, um único arquivo, sem dependências externas) que
demonstra a interface do **PE Browser**: barra de navegação com abas, seletor de
perfil gráfico (AUTO / PERFORMANCE / COMPATIBILITY), o modo **USB DISPLAY
OPTIMIZATION** e o painel **VIDEO & GPU DIAGNOSTICS**.

> **Importante:** esta página mostra os dados que um site tem **permissão real** de
> ler do navegador — GPU via WebGL, núcleos lógicos do processador, resolução da tela
> — e toca um vídeo de verdade se você colar um link do YouTube. O resto (versão do
> driver, modelo do adaptador USB, uso real de CPU/RAM, navegação livre para qualquer
> site) **nenhuma página web no mundo consegue ler** — é um limite de segurança do
> próprio navegador, não desta demonstração. O diagnóstico completo (via WMI do
> Windows) só existe no aplicativo desktop, feito com Electron, que é outro pacote,
> separado deste, e não pode ser hospedado como site.

## Rodar localmente

Não precisa de nada além de um navegador: basta abrir `index.html` diretamente, ou
servir a pasta com qualquer servidor estático simples:

```bash
npx serve .
# ou
python3 -m http.server 8080
```

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (pode ser público ou privado — Pages grátis
   exige público, a menos que você tenha GitHub Pro/Team/Enterprise).
2. Envie estes arquivos para o repositório:

   ```bash
   git init
   git add .
   git commit -m "Primeira versão do site PE Browser (demo)"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
   git push -u origin main
   ```

3. No GitHub, vá em **Settings → Pages**.
4. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
5. Em **Branch**, selecione `main` e a pasta `/ (root)` — já que o `index.html` está
   na raiz. Clique em **Save**.
6. Espere cerca de 1 minuto. O GitHub mostrará o endereço do site, no formato:

   ```
   https://SEU_USUARIO.github.io/SEU_REPOSITORIO/
   ```

Pronto — o site fica no ar, atualizado automaticamente a cada `git push` na branch
`main`.

## Estrutura

```
.
├── index.html   — a página inteira (HTML + CSS + JS em um único arquivo)
├── README.md    — este arquivo
└── LICENSE      — MIT
```

## O que é real e o que é simulado nesta página

| Dado | Real ou simulado | Por quê |
|---|---|---|
| GPU detectada | **Real** (WebGL `UNMASKED_RENDERER_WEBGL`) | O navegador expõe essa string de propósito; funciona em qualquer site. |
| Núcleos lógicos | **Real** (`navigator.hardwareConcurrency`) | API padrão do navegador. |
| Memória do dispositivo | **Real, mas aproximada** (`navigator.deviceMemory`) | Só existe em Chrome/Edge; vem arredondada por privacidade. |
| Resolução/profundidade da tela | **Real** (`window.screen`) | API padrão do navegador. |
| Vídeo do YouTube | **Real**, se você colar um link | Usa o player oficial embutido do YouTube. |
| Versão do driver, modelo do adaptador USB | **Impossível a partir de um site** | Exige WMI do Windows — nenhum navegador permite isso a uma página, por segurança. |
| Uso de CPU/RAM em tempo real | **Simulado** | Navegadores não expõem uso de recursos do sistema. |
| Frames perdidos do vídeo real embutido | **Impossível de ler** | O player do YouTube é um `iframe` de outro domínio; ler suas métricas violaria a política de segurança entre origens (cross-origin), a mesma regra que te protege quando visita qualquer outro site. |

Trocar o perfil para COMPATIBILITY, por exemplo, aumenta deliberadamente os números
simulados de CPU e frames perdidos, disparando o aviso em "Gargalos identificados" —
isso é só para você ver essa lógica de alerta funcionando, não uma medição real.
