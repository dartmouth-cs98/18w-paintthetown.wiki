# User account
user: {
  id,
  email,
  name,
  team: team,
  unlocked: tool,
  friends,
  blocked
}

# tool
tool: {
  name,
  radius,
  sprite,
  physics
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

