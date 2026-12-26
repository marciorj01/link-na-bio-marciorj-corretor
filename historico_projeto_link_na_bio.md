# Histórico de Implementação: Link na Bio (Márcio Rogério)

> **Data de Conclusão**: 18 de Novembro de 2026  
> **Cliente / Projeto**: Consultoria Imobiliária Márcio Rogério (CRECI-PR F 59.138)  
> **Ambiente**: WordPress + Elementor V4 (Hospedagem Hostinger)  
> **Status**: Página Publicada e 100% Funcional  

---

## 1. Visão Geral do Projeto

O projeto consistiu em transformar um protótipo de alta fidelidade desenvolvido no **Google Stitch** (focado em navegação mobile editorial de luxo para o mercado imobiliário) em uma página real, funcional e editável no **WordPress com Elementor** sob o subdomínio `bio.marciorjcorretor.com.br`.

A composição preservou o estilo **Minimalismo Editorial Vanguardista**:
- **Cores principais**: Azul-marinho institucional (`#102B42` / `#001629`), Bege claro (`#F6F3EE` / `#FCF9F4`), Branco (`#FFFFFF`) e acentos Dourados (`#D9B77D` / `#FFDEA8`).
- **Tipografia**: Syne (títulos e autoridade) e DM Sans (legibilidade e descritivos).
- **Estrutura**: Containers nativos com grid mobile de 2 colunas, botão de conversão de alto impacto e vitrine de imóvel.

---

## 2. Configuração Técnica & Integração MCP

Para viabilizar a criação e manipulação remota da página diretamente pelo agente de inteligência artificial, foi configurado o servidor MCP do Elementor:

- **Nome do Servidor**: `mr-link-na-bio-elementor`
- **Endpoint**: `https://bio.marciorjcorretor.com.br/wp-json/mcp/mcp-adapter-default-server`
- **Usuário**: `marciokalid`
- **Arquivos de Configuração Atualizados**:
  1. `%USERPROFILE%\mcp-config.json`
  2. `%USERPROFILE%\.gemini\config\mcp_config.json`

```json
"mr-link-na-bio-elementor": {
  "type": "http",
  "url": "https://bio.marciorjcorretor.com.br/wp-json/mcp/mcp-adapter-default-server",
  "headers": {
    "Authorization": "Basic bWFyY2lva2FsaWQ6WU1maUtrVDZFeEQ3dzRwdTV2djFYcFVW"
  }
}
```

---

## 3. Detalhes da Página no WordPress

- **ID do Post / Página**: `7`
- **Título**: `Link na Bio - Márcio Rogério`
- **Slug**: `/link-na-bio-marcio-rogerio/`
- **Modelo de Página**: `elementor_canvas` (remove menus e rodapés do tema, garantindo foco total na bio)
- **Link de Edição no Elementor**:
  - `https://bio.marciorjcorretor.com.br/wp-admin/post.php?post=7&action=elementor`
- **Link Público / Ao Vivo**:
  - `https://bio.marciorjcorretor.com.br/link-na-bio-marcio-rogerio/`

---

## 4. Mapeamento dos Blocos, Cards e Links

```mermaid
flowchart TD
    Topo["Cabeçalho: Avatar + Nome + CRECI + Status Online"] --> CTA["Botão Principal: Falar no WhatsApp (41 99108-0293)"]
    CTA --> Grid["Grade dos 10 Cards Estratégicos (2 Colunas)"]
    
    subgraph GridCards ["10 Cards Interativos"]
        C1["1. Site Oficial"]
        C2["2. Homer Parcerias (Vitrine Brasil)"]
        C3["3. QuintoAndar Captação (Vender/Alugar)"]
        C4["4. QuintoAndar Vitrine (Portfólio)"]
        C5["5. Loft Seguro Locação (WhatsApp Direto)"]
        C6["6. Sprint Financiamento (Simulação)"]
        C7["7. Serras Gaúchas (Gramado & Canela)"]
        C8["8. Lançamentos (Em Obras & Prontos)"]
        C9["9. Studios Compactos (Rentabilidade)"]
        C10["10. Sobre Márcio (Trajetória & CRECI)"]
    end
    
    Grid --> Vitrine["Vitrine: Imóvel Destaque Batel (R$ 2.450.000)"]
    Vitrine --> Redes["Redes Sociais: Instagram, Facebook, E-mail, WhatsApp"]
    Redes --> Rodape["Rodapé: Link Empreendimentos + CRECI Institucional"]
```

### Tabela Detalhada dos 10 Quadrados:

| # | Título | Subtítulo / Descrição | URL de Destino |
|---|---|---|---|
| **1** | **Site Oficial** | `marciorjcorretor.com.br` | `https://marciorjcorretor.com.br` |
| **2** | **Homer Parcerias** | `Vitrine de Imóveis Brasil` | `https://marcirogerio.homer.com.br/` |
| **3** | **QuintoAndar Captação** | `Vender ou Alugar Imóvel` | `https://portalcaptacao.quintoandar.com.br/marciorj01-59138` |
| **4** | **QuintoAndar Vitrine** | `Vitrine Nacional QuintoAndar` | `http://quin.to/fjaocm5u` *(provisório)* |
| **5** | **Loft Seguro Locação** | `Garantia & Seguro Fiança` | `https://wa.me/5541991080293?text=Olá, Márcio...` |
| **6** | **Sprint Financiamento** | `Financiamento de Imóveis` | `https://app.sousprint.com.br/p/marcio-rogerio-de-jesus-b41410` |
| **7** | **Serras Gaúchas** | `Gramado & Canela` | `https://marciorjcorretor.com.br/empreendimentos/` |
| **8** | **Lançamentos** | `Em Obras & Prontos` | `https://marciorjcorretor.com.br/empreendimentos/` |
| **9** | **Studios Compactos** | `Alta Rentabilidade` | `https://marciorjcorretor.com.br/empreendimentos/` |
| **10** | **Sobre Márcio** | `CRECI & Trajetória` | `https://marciorjcorretor.com.br/sobre/` |

### Canais de Contato Direto:
- **WhatsApp Principal**: `(41) 99108-0293` (Link direto: `https://wa.me/5541991080293`)
- **Instagram**: `@marciorogerio_corretor` (`https://instagram.com/marciorogerio_corretor`)
- **Facebook**: `@marciorjcorretor` (`https://facebook.com/marciorjcorretor`)
- **E-mail**: `marciorj.corretor@gmail.com` (`mailto:marciorj.corretor@gmail.com`)
- **Rodapé Institucional**: `https://marciorjcorretor.com.br/empreendimentos/`

---

## 5. Guia Rápido de Edição e Manutenção

### Como trocar links no Elementor
1. No painel de **Estrutura / Camadas** (à direita), clique no card que deseja editar (ex: `card-4-quinto-vitrine`).
2. No painel da esquerda, certifique-se de estar na primeira aba: **"Geral"** (e não em *Estilo*).
3. No campo **Link** dentro de Configurações, altere a URL.
4. Clique no botão verde **Atualizar** no rodapé.

### Como trocar imagens dos cards
1. Na janela de **Estrutura**, clique no elemento de imagem dentro do card (ex: `img-1-site`).
2. No painel da esquerda, clique no quadro da imagem e envie a nova foto da sua biblioteca ou computador.

### Como adicionar futuros cards (ex: Santa Catarina)
- No Elementor: Clique com o botão direito sobre qualquer um dos cards na tela ou na Estrutura e selecione **Duplicar**. Depois renomeie os textos e o link.
- Ou via IA: Basta solicitar aqui no chat: *"Adicione um novo quadrado para Santa Catarina com o link X"* que a atualização é feita automaticamente via MCP.

### Como definir esta página como raiz do domínio (`bio.marciorjcorretor.com.br/`)
1. No painel administrativo do WordPress (`wp-admin`), vá em **Configurações > Leitura**.
2. Em **"Sua página inicial exibe"**, marque a opção **"Uma página estática"**.
3. No campo **"Página inicial"**, selecione **"Link na Bio - Márcio Rogério"**.
4. Clique em **Salvar alterações**.
