Handleiding voorbereiden nieuw seizoen.

## 1. Welkomsbericht updaten

Zie [home.html.erb](/thomasbrus/ajaxb-supermanager/blob/master/app/views/pages/home.html.erb).

## 2. Regels updaten

Zie [rules.html.erb](/thomasbrus/ajaxb-supermanager/blob/master/app/views/pages/rules.html.erb).

## 3. Jaartallen aanpassen & deadline.

Find & replace (spreekt voor zich) & deadline aanpassen.

## 4. Superteams verwijderen

`bin/rake superteams:clear` (eerst lokaal).

## 5. Clubs aanpassen en opnieuw aanmaken

Zie [clubs.rake](/thomasbrus/ajaxb-supermanager/blob/master/lib/tasks/clubs.rake), pas de clubs aan voor het nieuw seizoen en run `bin/rake clubs:setup`.

## 6. Spelers verwijderen

In principe niet nodig want gebeurd al in voorgaande stap maar als importeren (gedeeltelijk) mislukt moet je dit eventueel opnieuw doen (`bin/rake players:clear`).

## 7. Spelers importeren

Exporteer Excel naar CSV (`db/data/players.csv`), dan eerste twee regels verwijderen. Zorg dat de CSV puntkomma's bevat i.p.v. komma's. Zorg dat de clubnamen overeenkomen met de afkortingen in `clubs.rake`.

Voer dan `bin/rake players:import` en zorg dat er geen waarschuwingen overblijven. Eventueel `bin/rake players:clear` opnieuw runnen om import opnieuw te starten. Check of 't gelukt is:

```ruby
[1] pry(main)> Player.count
   (0.2ms)  SELECT COUNT(*) FROM "players"
=> 414
[2] pry(main)> Club.count
   (0.1ms)  SELECT COUNT(*) FROM "clubs"
=> 18
[3] pry(main)> Coach.count
   (0.1ms)  SELECT COUNT(*) FROM "coaches"
=> 18
```

## 8. Deployen

Via Heroku: `git push heroku master`.

## 9. Tussenstand script updaten

Zie `weekly_ranking.rb` (#parse)...

## 10. Backup maken.

`heroku pg:backups:capture`

## 11. Live db voorbereiden

Herhaal vanaf stap 4:

- `heroku run rails c`
- Superteams verwijderen (`Superteam.destroy_all`)
- Teams/ploegen verwijderen (`Team.destroy_all`)
- Deelnemers verwijderen (`Contestant.where.not(email: ['huntinknico@gmail.com', 'thomas.brus@me.com']).destroy_all`)
- Tussenstanden verwijderen (`WeeklyRanking.destroy_all`)

## 11. Missende shirtjes (_precompile) 😱

... en contestants verwijderen & teams verwijderen.
