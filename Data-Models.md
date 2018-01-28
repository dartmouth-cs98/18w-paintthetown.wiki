# User account
user: {
  id,
  email,
  name,
  team,
  unlocked,
  friends,
  blocked
}

# team
team: {
  members: user,
  territory: building,
  bonuses
}

# Building
building: {
  model,
  leadTeam: team,
  paint
}

# POI
poi: {
  location,
  type,
  trivia,
  building
}

