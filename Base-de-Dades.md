# 🗄️ Base de Dades

![Diagrama](https://github.com/user-attachments/assets/f04a85d0-d2b4-435a-ae9e-e4b4de904ce1)

## 📌 Descripció

La base de dades del projecte conté diverses taules clau:

- **User:** informació dels usuaris.
- **Message:** missatges entre usuaris.
- **Project_like:** "m'agrada" que els usuaris donen als projectes.
- **Project:** tots els projectes creats pels usuaris.
- **Tag:** etiquetes de graus mitjans, superiors i famílies professionals.
- **Project_tags:** etiquetes assignades als projectes pels usuaris.
- **Project_tags_partner:** informació sobre projectes similars amb els mateixos tags.

## 🔗 Relacions entre les taules

- **User ↔ User (N:M):** molts usuaris poden tenir missatges amb molts altres usuaris.
- **User → Project (1:N):** un usuari pot tenir molts projectes.  
  - També relacionat amb **Project_like (N:M):** molts usuaris poden donar "m'agrada" a molts projectes.
- **Project ↔ Tag (N:M):**  
  1. L'usuari que crea el projecte pot afegir-hi diverses etiquetes.  
  2. Project_tags_part
