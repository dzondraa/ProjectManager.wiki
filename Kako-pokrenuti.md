- Klonirajte izvorni kod
- Izmenite parametre fajl server lokaciju i konekcioni string za bazu
`  "FileServerRoot": "C:\\Users\\nikol\\OneDrive\\Desktop\\private\\college\\ASP\\Utorak\\Utorak",
  "ConnectionStrings": {
    "DB": "Data Source=localhost\\SQLEXPRESS;Initial Catalog=Manager;Integrated Security=SSPI"
  }`
- Pokrenite projekat
- Zatrazite token
`POST /api/auth

Body
{
  "email": "dzondraa@gmail.com",
  "password": "asdasd123"
}
`
- Koristeci token mozete izvrsiti sve slucaje koriscenja (korisnik ima sve permisije)