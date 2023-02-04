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

# GetTeamTable(id)
Returns table for the team id, returns a blank team if it doesn't exist

# GetPlayerTeamTable(pl)
returns the table of the team the player is in

# TeamValid(id)
returns a bool to check if the team exists, used in most of these functions

# SyncTeams(pl)
function used for syncing teams when a player joins

# SetTeam(pl, id)
Sets the player's team to the specified id, example
SetTeam(pl, TEAM_SPECTATOR)

# TeamDescription(id)
Returns the description for that team

# TeamName(id)
Returns team name for the id

# TeamColor(id)
Returns team color for the id

# TeamGetPlayers(id)
Returns a table of players in that team