Ik ben begonnen met mijn oude code te plaatsen in het nieuwe visite kaartje wat allemaal erg makkelijk ging.

Ik ben begonnen door wat code aantepassen in het **Head.ejs** bestand. Dit was voor het eerst dat ik werkte met een speciale map voor mijn head en footer, maar toch heb ik makkelijk het css bestand kunnen linken en heb ik de title van de website aan kunnen passen. In de footer heb ik niets aangepast aangezien ik niet echt een footer heb.

Om data op te kunnen halen uit de database had ik een link nodig van de whoisfdnd pagina, voor mij was die link **https://whois.fdnd.nl/api/v1/member/daan-carstens**. Deze link heb ik in mijn **index.js** kunnen plaatsen en linken met mijn pagina zodat ik hier de data uit kan halen.

Hierna moest ik dus die code ophalen uit de API zelf, dat deed ik vervolgens met dit stukje code wat ervoor zorgt dat alles word ingeladen en vervolgens de data wordt geladen. Hier heb ik ook een console log gebruikt zodat ik in de terminal kan zien dat de data er is.
```
const data = await fetch(url).then((response) => response.json())
console.log(data)
```

## Showen van data

Om de data uit de API te halen had ik speciale code nodig die werkt met EJS. Op het begin had ik even wat moeite met deze code om deze code te vinden, maar gellukig hadden wij een voorbeeld in een les van Justus dus heb ik naar zijn voorbeeld gekeken en een stukje van die code gebruikt om mijn data te kunnen tonen. Ik heb ook een image die ik uit de API heb gehaald, die staat in de HTML dan ook in een img tag
```
<dl>
    <dt><%= member.role %></dt><dd>role</dd>
    <dt><%= member.gitHubHandle %></dt><dd>Github handle</dd>
    <dt>Media college Amsterdam</dt><dd>Vorige opleiding</dd>
</dl>
```

```
<img src="<%= member.avatar %>" alt="Creative Coder" class="img1">
```