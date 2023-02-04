# Info
Whenever you see "pl" short for player, that means it in most cases either accepts a steamid, or a player table
Whenever you see "id" short for teamid, that means it takes a number that is the id of a team

# createTeam(table)
Example:
`TEAM_SPECTATOR = createTeam({
    name = "Spectator",
    description = "You are dead!",
    color = {1,1,1},
    default = true
})`


# SetDefaultTeam(id)

`SetDefaultTeam(TEAM_SPECTATOR)`

# GetDefaultTeam() 


# GetTeam(pl)
Returns the id of the table
# GetTeamTable(pl)

# TeamValid(id)

# SyncTeams(pl)

# SetTeam(pl, id)

# TeamDescription(id)

# TeamName(id)

# TeamColor(id)

# TeamGetPlayers(id)