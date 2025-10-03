# 🎬 API REST – Compra de Ingressos de Cinema

## Casos de uso

- Listar e gerenciar as **salas** disponíveis.  
- Listar e gerenciar os **assentos** de cada sala.  
- Realizar a **compra do ingresso**, relacionando sala, assento, filme e horário.  

---

## Recursos

- `salas`  
- `assentos`  
- `ingressos`  

---

## Endpoints

### 📌 Salas

| Descrição | URI | Método HTTP | Corpo | Resposta Esperada | Erros esperados |
|-----------|-----|-------------|-------|-------------------|-----------------|
| Listar todas as salas | `/salas` | `GET` | Vazio | `200 OK` | Nenhum |
| Obter detalhes de uma sala | `/salas/{sala-id}` | `GET` | Vazio | `200 OK` | `404 Not Found` – sala não encontrada |
| Criar uma nova sala | `/salas` | `POST` | `{ "nome": "Sala 01" }` | `201 Created` | `400 Bad Request` – dados inválidos |
| Atualizar uma sala | `/salas/{sala-id}` | `PUT` | `{ "nome": "Sala Principal" }` | `200 OK` | `404 Not Found` – sala não encontrada |
| Deletar uma sala | `/salas/{sala-id}` | `DELETE` | Vazio | `200 OK` | `404 Not Found` – sala não encontrada |

---

### 📌 Assentos

| Descrição | URI | Método HTTP | Corpo | Resposta Esperada | Erros esperados |
|-----------|-----|-------------|-------|-------------------|-----------------|
| Listar assentos de uma sala | `/salas/{sala-id}/assentos` | `GET` | Vazio | `200 OK` | `404 Not Found` – sala não encontrada |
| Obter detalhes de um assento | `/salas/{sala-id}/assentos/{assento-id}` | `GET` | Vazio | `200 OK` | `404 Not Found` – assento não encontrado |
| Criar assento em uma sala | `/salas/{sala-id}/assentos` | `POST` | `{ "codigo": "A1" }` | `201 Created` | `400 Bad Request` – dados inválidos |
| Atualizar assento | `/salas/{sala-id}/assentos/{assento-id}` | `PUT` | `{ "codigo": "B5" }` | `200 OK` | `404 Not Found` – assento não encontrado |
| Deletar assento | `/salas/{sala-id}/assentos/{assento-id}` | `DELETE` | Vazio | `200 OK` | `404 Not Found` – assento não encontrado |

---

### 📌 Ingressos

| Descrição | URI | Método HTTP | Corpo | Resposta Esperada | Erros esperados |
|-----------|-----|-------------|-------|-------------------|-----------------|
| Listar ingressos de um usuário | `/usuarios/{usuario-id}/ingressos` | `GET` | Vazio | `200 OK` | `404 Not Found` – usuário não encontrado |
| Comprar ingresso | `/ingressos` | `POST` | `{ "usuarioId": 123, "salaId": 1, "assentoId": 10, "filme": "Filme X", "horario": "20:00" }` | `201 Created` | `400 Bad Request` – dados inválidos, `409 Conflict` – assento já ocupado |
| Obter detalhes de um ingresso | `/ingressos/{ingresso-id}` | `GET` | Vazio | `200 OK` | `404 Not Found` – ingresso não encontrado |
| Cancelar ingresso | `/ingressos/{ingresso-id}` | `DELETE` | Vazio | `200 OK` | `404 Not Found` – ingresso não encontrado |
