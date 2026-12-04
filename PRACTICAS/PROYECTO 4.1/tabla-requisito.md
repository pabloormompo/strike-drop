# STRIKE DROP

## TABLA DE REQUISITOS Y VALIDACIONES

| Requisito | Atributo HTML5 | Validación cliente | Validación servidor |
|---|---|---|---|
| Nombre obligatorio | `required minlength="1" maxlength="100"` | Navegador rechaza si está vacío o supera 100 caracteres | Backend comprueba que no esté vacío y tenga máximo 100 caracteres |
| Apellidos obligatorios | `required minlength="1" maxlength="100"` | Navegador rechaza si está vacío o supera 100 caracteres | Backend comprueba que no esté vacío y tenga máximo 100 caracteres |
| Email obligatorio | `required type="email"` | Navegador rechaza si está vacío o no tiene formato de email válido | Backend comprueba que no esté vacío y tenga un formato válido |
| Teléfono de 9 cifras | `type="tel" pattern="[0-9]{9}"` | Navegador rechaza si no contiene exactamente 9 cifras | Backend comprueba que tenga exactamente 9 cifras |
| Número de pedido obligatorio (8 cifras) | `required type="text" pattern="[0-9]{8}"` | Navegador rechaza si está vacío o no contiene exactamente 8 cifras | Backend comprueba que tenga exactamente 8 cifras |
| Motivo de consulta obligatorio | `required minlength="1" maxlength="200"` | Navegador rechaza si está vacío o supera 200 caracteres | Backend comprueba que no esté vacío y tenga máximo 200 caracteres |
