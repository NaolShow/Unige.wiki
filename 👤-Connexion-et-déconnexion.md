# 👤 Connexion et déconnexion

La connexion et la déconnexion à OGE est très simple.

Tout d’abord, vous devez créer une instance d’Oge, puis vous pouvez appeler depuis cette dernière la méthode:

- bool **Login**(username, password)

```csharp
// On crée une instance d'OGE
Oge oge = new Oge();
// On se connecte à un compte
oge.Login("xy12345", "mypassword");
```

Vous avez peut-être vu que la méthode Login renvoie également un booléen. Ce dernier renvoie vrai si la connexion est réussie et donc que les identifiants sont corrects:

```csharp
// On se connecte et on vérifie que les identifiants sont valides
if (oge.Login("xy12345", "mypassword")) {
 
	Console.WriteLine("Vous êtes connecté à votre compte OGE!");

} else {

	Console.WriteLine("Vos identifiants sont incorrects");

}
```