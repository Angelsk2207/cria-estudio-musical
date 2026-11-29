# Cria — Estúdio de Música

Interface web responsiva para compor letras, descrever estilos e operar um backend de geração de música. Aplicativo com manifesto PWA, ícones e cache offline da interface.

## Publicação

Acesse a versão web pelo GitHub Pages (HTTPS), abra o menu do navegador e escolha **Adicionar à tela inicial** ou **Instalar app**.

## Estado real dos recursos

Este repositório hospeda a interface estática. GitHub Pages não executa Python, modelos de IA ou processamento de áudio. A geração só funciona com um backend externo compatível, ligado e acessível via HTTPS/CORS. O código de backend do projeto anterior suporta geração de texto para música via Ollama + ACE-Step, sem integração de arquivos de voz nem clonagem vocal.

A tela pode gravar ou selecionar uma amostra e guardar um perfil local no navegador (IndexedDB). Essa amostra não é enviada ao servidor atual e não é clonada na música. A opção “Minha voz” bloqueia a geração para não fingir que o servidor conseguiu usá-la. Uploads de referência de áudio/instrumento também são apenas interface até o backend receber e processar esses arquivos.

Não há créditos na interface. Isso não elimina os limites de computação, memória, armazenamento, energia e disponibilidade do servidor.

## Segurança

Não exponha um servidor de geração sem autenticação e proteção. Não configure segredos no frontend: qualquer código publicado no GitHub Pages é público.
