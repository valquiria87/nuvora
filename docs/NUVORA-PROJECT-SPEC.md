# NUVORA — Especificação do Projeto

**Versão:** 1.0  
**Status:** Planejamento e definição do produto  
**Posicionamento:** Plataforma de personagens de inteligência artificial  
**Slogan:** Seu mundo. Seus personagens.

---

## 1. Visão do produto

A NUVORA será uma plataforma digital na qual usuários poderão descobrir, criar, personalizar e interagir com personagens de inteligência artificial.

O produto permitirá experiências variadas, incluindo amizade, romance, entretenimento, fantasia, aprendizado e orientação.

A proposta é oferecer liberdade para que cada usuário construa seu próprio universo de personagens.

## 2. Objetivos do projeto

### Objetivos comerciais
- Desenvolver um produto digital com potencial de monetização.
- Construir uma plataforma escalável e multiusuário.
- Oferecer planos gratuitos e pagos.
- Criar oportunidades futuras para uma comunidade de criadores.

### Objetivos de portfólio
Demonstrar competências em:
- Desenvolvimento full-stack.
- Integração com APIs de inteligência artificial.
- Engenharia de prompts.
- Autenticação e autorização.
- Modelagem e gerenciamento de banco de dados.
- Desenvolvimento de aplicações responsivas.
- Segurança e proteção de dados.
- Integração de serviços e arquitetura de software.

## 3. Público-alvo

Pessoas adultas interessadas em:
- Conversar com personagens de IA.
- Criar personagens personalizados.
- Explorar experiências narrativas.
- Ter companheiros virtuais fictícios.
- Aprender e praticar idiomas.
- Participar de experiências de entretenimento.

**Público inicial:** maiores de 18 anos.

## 4. Plataformas e idiomas

### Plataformas
A aplicação será desenvolvida como uma Progressive Web App (PWA), com interface responsiva para:
- Android.
- iOS.
- Computadores e notebooks.

### Idiomas iniciais
- Português brasileiro (PT-BR).
- Inglês (EN).

A arquitetura deverá permitir adicionar outros idiomas futuramente.

## 5. Experiência do usuário

### Visitantes
Sem autenticação, será possível:
- Acessar a página inicial.
- Explorar o catálogo.
- Visualizar perfis de personagens.

### Usuários autenticados
Será possível:
- Conversar com personagens.
- Criar e personalizar personagens.
- Salvar personagens favoritos.
- Consultar conversas anteriores.
- Gerenciar preferências e privacidade.

## 6. Cadastro e conta

Métodos previstos:
- E-mail e senha.
- Login com Google.
- Recuperação de senha por e-mail.

### Perfil do usuário
- Nome de exibição.
- Avatar opcional.
- Idioma preferido.
- Personagens criados.
- Favoritos.
- Configurações de privacidade.

### Área pessoal — Minha Nuvora
- Meus personagens.
- Favoritos.
- Conversas recentes.
- Personagens descobertos.
- Configurações da conta.

## 7. Catálogo de personagens

Categorias iniciais:
- Românticos.
- Amigos.
- Mentores.
- Fantasia.

Cada personagem terá uma página de apresentação contendo:
- Nome.
- Imagem.
- Descrição.
- Personalidade.
- História.
- Características principais.
- Idiomas disponíveis.
- Botão para iniciar conversa.

## 8. Criação de personagens

O usuário poderá criar personagens manualmente ou com auxílio de inteligência artificial.

### Campos de personalização
- Nome.
- Idade fictícia.
- Aparência.
- Personalidade.
- Temperamento.
- História de vida.
- Profissão.
- Interesses.
- Estilo de comunicação.
- Tipo de interação.
- Idioma.

### Aparência visual
Possibilidades previstas:
- Escolher imagens de uma galeria.
- Gerar imagens com inteligência artificial.
- Enviar imagens de referência próprias.

A plataforma deverá estabelecer regras de direitos de imagem, consentimento e uso responsável.

## 9. Conversas com inteligência artificial

Funcionalidades previstas:
- Respostas contextualizadas.
- Personalidade consistente.
- Histórico de conversas.
- Memória básica.
- Memória avançada nos planos pagos.
- Exclusão e reinicialização de conversas.
- Suporte aos idiomas iniciais.

Os personagens deverão ser identificados claramente como personagens fictícios controlados por inteligência artificial.

## 10. Memória e continuidade

A plataforma deverá permitir que os personagens mantenham contexto entre conversas, conforme as permissões e configurações do usuário.

A memória deverá:
- Ser controlada pelo usuário.
- Respeitar limites de armazenamento.
- Permitir exclusão e redefinição.
- Ser isolada por conta.
- Diferenciar histórico de conversa e informações persistentes.

## 11. Modelo de negócio

A proposta inicial contempla três modalidades.

### Free
- Acesso limitado a personagens.
- Limite de mensagens.
- Memória básica.
- Recursos essenciais.

### Premium
- Mais mensagens.
- Mais possibilidades de personalização.
- Memória avançada.
- Recursos adicionais.

### Plus
- Recursos avançados.
- Possibilidade de interação por voz.
- Avatares animados.
- Funcionalidades adicionais.

**Observação:** preços, limites e benefícios definitivos serão definidos após testes de custos de infraestrutura, modelos de IA e comportamento dos usuários.

## 12. Segurança, privacidade e conformidade

A arquitetura deverá considerar:
- Separação de dados entre usuários.
- Autenticação segura.
- Controle de permissões.
- Proteção de credenciais e chaves de API.
- Exclusão de dados e contas.
- Política de privacidade.
- Termos de uso.
- Moderação de conteúdo.
- Proteção de menores e restrição de acesso para adultos.
- Adequação à LGPD e demais normas aplicáveis.

A confirmação de idade deverá ser acompanhada de medidas adequadas de proteção e conformidade.

## 13. Arquitetura tecnológica proposta

As tecnologias abaixo são propostas iniciais e poderão ser ajustadas conforme validação técnica e financeira.

| Camada | Tecnologia proposta |
|---|---|
| Linguagem | TypeScript |
| Frontend | Next.js |
| Interface | Tailwind CSS |
| Backend | Next.js / APIs |
| Banco de dados | PostgreSQL |
| Autenticação | Supabase Auth |
| Infraestrutura de dados | Supabase |
| Inteligência artificial | Provedor de modelos via API |
| Versionamento | Git e GitHub |
| Hospedagem | Serviço compatível com uso comercial |

A escolha definitiva do provedor de IA e da hospedagem dependerá de custos, disponibilidade, limites e condições comerciais.

## 14. Roadmap

### Fase 1 — Fundação
- Definição da marca.
- Especificação do produto.
- Repositório GitHub.
- Arquitetura inicial.
- Identidade visual.

### Fase 2 — MVP
- Página inicial.
- Catálogo de personagens.
- Cadastro e login.
- Perfil do usuário.
- Criação de personagens.
- Interface de conversação.
- Integração com IA.
- Histórico básico.

### Fase 3 — Evolução
- Memória avançada.
- Personalização visual.
- Favoritos.
- Internacionalização.
- Melhorias de segurança e moderação.

### Fase 4 — Monetização
- Planos pagos.
- Pagamentos.
- Controle de consumo.
- Gestão de assinaturas.

### Fase 5 — Recursos avançados
- Voz.
- Avatares animados.
- Comunidade de criadores.
- Compartilhamento de personagens.
- Recursos adicionais de interação.

## 15. Recursos futuros

Possibilidades para versões posteriores:
- Conversas por voz.
- Chamadas com personagens.
- Avatares animados.
- Diário do personagem.
- Cartas e mensagens especiais.
- Galeria de memórias.
- Compartilhamento de personagens.
- Comunidade de criadores.

## 16. Critérios gerais de qualidade

A plataforma deverá priorizar:
- Experiência responsiva.
- Interface intuitiva.
- Desempenho adequado.
- Segurança.
- Privacidade.
- Acessibilidade.
- Escalabilidade.
- Manutenibilidade.
- Controle de custos de IA.

## 17. Resultado esperado

Entregar uma plataforma funcional, segura e comercialmente sustentável, capaz de permitir a descoberta, criação e interação com personagens de inteligência artificial.

O projeto também deverá servir como demonstração prática de competências em desenvolvimento de software, integração de APIs, inteligência artificial e construção de produtos digitais.

---

**NUVORA — Seu mundo. Seus personagens.**
