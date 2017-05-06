# class Gamestate
 * map
 * world objects (e.g., chests)
 * players
   * status: position, hp, ...
   * inventory

# class Rules
 * game parameters (settings)
 + m.b. interactions

# class Connection
 * flag local / flag remote
 * pipe - used if local
 * socket - used if remote

# class Host
 * connections to players
 * ruleset
 * gamestate

# class Client
 * connection to host
 * graphics
