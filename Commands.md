# Commands

This page provides a comprehensive list of all commands available in YouTube Channel Notifier.

## Channel Management Commands

These commands allow you to manage the YouTube channels you want to monitor.

```bash
# Add a new YouTube channel to monitor
php artisan channels:add

# List all your monitored channels
php artisan channels:list

# Remove a channel you no longer want to track
php artisan channels:remove

# Mute a channel to stop receiving notifications
php artisan channels:mute
```

## Video Management Commands

These commands help you manage video tracking and notifications.

```bash
# See all videos the notifier has discovered
php artisan videos:list

# Manually check your channels for new videos
php artisan channels:check
```

## Installation Commands

These commands are used during the installation process.

```bash
# Install dependencies after cloning the repository
composer install

# Run the interactive installer
php artisan app:install

# For manual installation
cp .env.example .env
php artisan key:generate
php artisan migrate
```

## Testing Commands

```bash
# Run all tests using Pest
./vendor/bin/pest
```

## Scheduler Setup

To enable automatic video checking, add this cron entry to your server:

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```