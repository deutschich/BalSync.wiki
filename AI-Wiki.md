# Wiki written by AI (seems to be good)


# BalSync Wiki Documentation

## Table of Contents
1. [Home](#home)
2. [Features](#features)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Commands](#commands)
6. [Database Setup](#database-setup)
7. [API for Developers](#api-for-developers)
8. [FAQ](#faq)

## Home

BalSync is a Minecraft plugin that synchronizes player balances across multiple servers using a MySQL database. It's designed for server networks that need consistent economy data across all instances.

**Key Features:**
- Real-time balance synchronization
- Multi-server support
- MySQL database integration
- Automatic saving and loading
- Offline change monitoring
- Multi-language support

## Features

### Core Features
- **Cross-Server Synchronization**: Keeps player balances consistent across all servers in your network
- **Vault Integration**: Works with any Vault-compatible economy plugin
- **Automatic Saving**: Configurable auto-save intervals
- **Database Polling**: Detects external balance changes from other servers
- **Offline Monitoring**: Tracks balance changes even when players are offline
- **Multi-Language**: Supports multiple languages with customizable messages

### Advanced Features
- **Delta-Based Updates**: Uses atomic operations to prevent data conflicts
- **Connection Pooling**: Efficient database connection management
- **Configurable Reset**: Option to reset balances on join before loading from database
- **Player Notifications**: Notify players when their balance changes externally
- **Graceful Shutdown**: Saves all balances on server shutdown

## Installation

### Prerequisites
1. **Minecraft Server**: Spigot, Paper, or any Bukkit-based server (1.20+ recommended)
2. **Vault Plugin**: Required for economy integration
3. **Economy Plugin**: Any Vault-compatible economy plugin (EssentialsX, CMI, etc.)
4. **MySQL Database**: MySQL 5.7+ or MariaDB 10.3+
5. **Java**: Java 17 or higher

### Installation Steps
1. Download the latest BalSync.jar from the [Releases page](https://github.com/deutschich/BalSync/releases)
2. Place the JAR file in your server's `plugins/` directory
3. Start or restart your server to generate configuration files
4. Stop the server and configure `plugins/BalSync/config.yml`
5. Restart the server

### Database Setup
Ensure your MySQL database is accessible from all servers. Create a database and user with appropriate permissions:
```sql
CREATE DATABASE minecraft;
CREATE USER 'balsync'@'%' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON minecraft.* TO 'balsync'@'%';
FLUSH PRIVILEGES;
```

## Configuration

### config.yml
The main configuration file is located at `plugins/BalSync/config.yml`:

```yaml
# Database Configuration
database:
  host: "localhost"
  port: 3306
  database: "minecraft"
  username: "root"
  password: "password"
  use-ssl: false
  connection-pool:
    maximum-pool-size: 10
    minimum-idle: 5
    connection-timeout: 30000
    idle-timeout: 600000

# Plugin Settings
settings:
  # Auto-save interval in seconds (0 to disable)
  auto-save-interval: 60
  
  # Whether to save on player quit
  save-on-quit: true
  
  # Starting balance for new players
  starting-balance: 100.0
  
  # Locale for messages (en, de, etc.)
  locale: "en"
  
  # Reset to zero before loading from database on join
  reset-on-join: false
  
  # Monitor offline balance changes when auto-save-interval = 0
  monitor-offline-changes: true
  
  # Poll database for changes (interval in seconds, 0 = disabled)
  db-poll-interval: 10
  
  # Notification when balance is changed externally
  notify-on-external-change: true

# Database Table Configuration
tables:
  player_balances:
    table-name: "player_balances"
    uuid-column: "player_uuid"
    balance-column: "balance"
    last-updated-column: "last_updated"
```

### Configuration Details

#### Database Settings
| Setting | Description | Default |
|---------|-------------|---------|
| `database.host` | MySQL server hostname | localhost |
| `database.port` | MySQL server port | 3306 |
| `database.database` | Database name | minecraft |
| `database.username` | Database username | root |
| `database.password` | Database password | password |
| `database.use-ssl` | Use SSL for connection | false |
| `database.connection-pool.*` | HikariCP connection pool settings | See config |

#### Plugin Settings
| Setting | Description | Default |
|---------|-------------|---------|
| `auto-save-interval` | Seconds between automatic saves (0 = disabled) | 60 |
| `save-on-quit` | Save balance when player quits | true |
| `starting-balance` | Default balance for new players | 100.0 |
| `locale` | Language for messages (en, de, etc.) | en |
| `reset-on-join` | Reset to 0 before loading from DB | false |
| `monitor-offline-changes` | Track offline player balance changes | true |
| `db-poll-interval` | Check for external DB changes (seconds) | 10 |
| `notify-on-external-change` | Notify players of external changes | true |

### Messages Configuration
BalSync supports multiple languages. Default messages are in `messages_en.yml`. Create a `messages.yml` in the plugin folder to override messages, or use locale-specific files like `messages_de.yml`.

Example `messages_en.yml`:
```yaml
prefix: "&8[&6BalSync&8] &7"
no-permission: "&cYou don't have permission to use this command!"
config-reloaded: "&aConfiguration reloaded successfully!"
balance-loaded: "&aYour balance has been synchronized with the database."
balance-saved: "&aAll player balances have been saved to the database."
database-connected: "&aSuccessfully connected to the database!"
database-error: "&cDatabase error occurred. Check console for details."
player-not-found: "&cPlayer not found!"
usage: "&cUsage: /balsync [reload|save|load]"
balance-external-change: "&eYour balance was updated externally: &6{old} &e→ &6{new}"
balance-reset: "&aYour balance was reset to &e${0}&a before loading from database."
offline-change-detected: "&7Offline balance change detected and saved."
```

## Commands

### Admin Commands
All commands require `balsync.admin` permission (OP by default).

#### `/balsync reload`
Reloads the configuration and messages from disk.
```
Usage: /balsync reload
Permission: balsync.admin
```

#### `/balsync save`
Saves all player balances to the database immediately.
```
Usage: /balsync save
Permission: balsync.admin
```

#### `/balsync load`
Loads your balance from the database (player-only command).
```
Usage: /balsync load
Permission: balsync.admin
```

#### `/balsync status`
Displays plugin status and current configuration.
```
Usage: /balsync status
Permission: balsync.admin
```

Example output:
```
=== BalSync Status ===
Auto-save interval: 60s
Database polling: 10s
Reset on join: false
Offline monitoring: true
```

## Database Setup

### Table Structure
BalSync creates the following table structure:

```sql
CREATE TABLE `player_balances` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `player_uuid` CHAR(36) UNIQUE NOT NULL,
  `player_name` VARCHAR(16),
  `balance` DECIMAL(15, 2) NOT NULL DEFAULT 100.00,
  `last_updated` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX `idx_uuid` (`player_uuid`)
) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci ENGINE=InnoDB;
```

### Manual Database Operations

#### View All Balances
```sql
SELECT player_uuid, player_name, balance, last_updated 
FROM player_balances 
ORDER BY balance DESC;
```

#### Reset All Balances
```sql
UPDATE player_balances 
SET balance = 100.00 
WHERE 1=1;
```

#### Fix Player UUID/Name Mismatch
```sql
UPDATE player_balances 
SET player_name = 'NewPlayerName' 
WHERE player_uuid = 'uuid-here';
```

## API for Developers

### Getting the Plugin Instance
```java
BalSyncPlugin plugin = BalSyncPlugin.getInstance();
```

### Accessing Managers
```java
// Get the BalanceManager
BalanceManager balanceManager = plugin.getBalanceManager();

// Get the DatabaseManager
DatabaseManager databaseManager = plugin.getDatabaseManager();

// Get the TranslationManager
TranslationManager translationManager = plugin.getTranslationManager();
```

### Saving a Player's Balance
```java
OfflinePlayer player = Bukkit.getOfflinePlayer(uuid);
balanceManager.savePlayerBalance(player);
```

### Loading a Player's Balance
```java
Player player = Bukkit.getPlayer(uuid);
balanceManager.loadPlayerBalance(player);
```

### Custom Events
BalSync doesn't currently fire custom events, but you can hook into the existing Bukkit events and check BalSync's state.

### Database Access
```java
DatabaseManager dbManager = BalSyncPlugin.getInstance().getDatabaseManager();
double balance = dbManager.getBalance(player.getUniqueId());
```

## FAQ

### General Questions

**Q: Can I use SQLite instead of MySQL?**
A: No, BalSync only supports MySQL/MariaDB for multi-server synchronization.

**Q: Does BalSync work with offline-mode servers?**
A: Yes, but all servers must use the same UUID system (online or offline mode consistently).

**Q: What happens if the database goes offline?**
A: The plugin will disable itself on startup if it can't connect. During runtime, errors will be logged but the plugin will continue operating with cached data.

### Performance Questions

**Q: How many database connections does BalSync use?**
A: It uses a connection pool configured in `config.yml`. Default maximum is 10 connections.

**Q: Does polling the database cause lag?**
A: Polling runs asynchronously and has minimal impact. Adjust `db-poll-interval` to balance performance and synchronization speed.

**Q: What's the impact of `auto-save-interval: 0`?**
A: With auto-save disabled, balances are only saved on quit (if enabled) and through manual commands. Offline monitoring can help track changes.

### Configuration Questions

**Q: Should I enable `reset-on-join`?**
A: Only if you want to reset players' local balances to 0 before loading from the database. Useful for certain game modes.

**Q: What's the difference between `auto-save-interval` and `db-poll-interval`?**
A: Auto-save saves local balances to the database. DB-polling checks the database for changes made by other servers.

**Q: When should I disable `monitor-offline-changes`?**
A: Disable it if you have performance issues or if all balance changes happen through your plugin/Vault.

### Troubleshooting

**Q: Balances aren't synchronizing between servers**
1. Check database connectivity on all servers
2. Verify all servers use the same database and table
3. Check that `db-poll-interval` is greater than 0
4. Verify that players have the same UUID on all servers

**Q: "Vault economy not found" error**
1. Install Vault plugin
2. Install an economy plugin (EssentialsX, CMI, etc.)
3. Restart the server

**Q: Database connection errors**
1. Verify MySQL credentials in config.yml
2. Check if MySQL is running and accessible
3. Verify the database user has proper permissions
4. Check firewall settings

**Q: Plugin won't enable**
1. Check server logs for specific errors
2. Verify Java version (17+ required)
3. Check for conflicting plugins
4. Ensure all dependencies are installed

### Advanced Usage

**Q: Can I use BalSync with multiple economy plugins?**
A: BalSync uses Vault, which acts as an abstraction layer. It will work with whichever economy plugin Vault is connected to.

**Q: How do I migrate from another synchronization plugin?**
1. Export your balances to a CSV file
2. Import them into BalSync's table structure
3. Configure BalSync with your existing database

**Q: Can I customize the balance loading process?**
A: Yes, you can modify the `loadPlayerBalance` method in BalanceManager.java to add custom logic.

## Support

For additional support:
- Check the [GitHub Issues](https://github.com/deutschich/BalSync/issues)
- Review the [Wiki](https://github.com/deutschich/BalSync/wiki)
- Join our [Discord server](https://discord.gg/example) (if available)

## License

BalSync is licensed under the MIT License. See the LICENSE file for details.