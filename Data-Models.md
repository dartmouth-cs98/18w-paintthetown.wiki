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
  physics,
  usesPerDay
}

# team
team: {
  members: user,
  territory: block,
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
  block,
  type,
  trivia,
  building
}

# Map
map: {
  points: poi,
  blocks: block,
}

# Block (territory on map)
block: {
  location,
  requiredPOI poi
}

