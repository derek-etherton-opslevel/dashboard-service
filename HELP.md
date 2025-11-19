# Getting Help

This document provides guidance on troubleshooting common issues with the Dashboard Service application.

## General Troubleshooting

If you encounter issues while developing or running the application, try the following steps:

### Common Solutions

1. **Server Issues**
   - Stop the Rails web server (Ctrl-C) and restart it
   - Stop Spring using `bin/spring stop` and restart the server
   - Check if another process is using port 3000

2. **Database Issues**
   - Ensure migrations are up to date: `rails db:migrate`
   - Try resetting the database: `rails db:reset` (WARNING: This deletes all data)
   - Check database status: `rails db:migrate:status`

3. **Dependency Issues**
   - Re-run `bundle install` to ensure all gems are installed
   - Try `bundle update` if version conflicts occur
   - Delete `Gemfile.lock` and run `bundle install` if all else fails

4. **Asset Issues**
   - Clear the asset cache: `rails assets:clobber`
   - Precompile assets: `rails assets:precompile`
   - Check browser console for JavaScript errors

5. **Test Failures**
   - Ensure test database is set up: `rails db:test:prepare`
   - Run a specific test to isolate the issue
   - Check test logs in `log/test.log`

## Debugging Tips

- **Check the logs**: Development logs are in `log/development.log`
- **Use the Rails console**: `rails console` to test code interactively
- **Enable debugging**: Use the `debug` gem to set breakpoints
- **Check error messages carefully**: They often point to the exact issue
- **Google the error**: Many Rails errors are well-documented online
- **Use Stack Overflow**: Search for similar issues or ask a new question

## Development Environment Setup

### Ruby Version Issues

Ensure you're using Ruby 3.1.2:
```bash
ruby -v
# Should show: ruby 3.1.2
```

If using rbenv:
```bash
rbenv install 3.1.2
rbenv local 3.1.2
```

If using rvm:
```bash
rvm install 3.1.2
rvm use 3.1.2
```

### Bundler Issues

Check your Bundler version:
```bash
bundle -v
```

If needed, install a specific version:
```bash
gem install bundler -v 2.3.14
```

## Production Issues

### Heroku Deployment

- View logs: `heroku logs --tail`
- Check dyno status: `heroku ps`
- Restart the application: `heroku restart`
- Run migrations: `heroku run rails db:migrate`
- Access Rails console: `heroku run rails console`

### Environment Variables

Ensure all required environment variables are set:
```bash
heroku config
```

Add missing variables:
```bash
heroku config:set VARIABLE_NAME=value
```

## Common Error Messages

### "Could not find gem"
**Solution**: Run `bundle install`

### "Migrations are pending"
**Solution**: Run `rails db:migrate`

### "PG::ConnectionBad" (PostgreSQL)
**Solution**: Check DATABASE_URL and ensure PostgreSQL is running

### "ExecJS::ProgramError"
**Solution**: Ensure Node.js is installed and JavaScript runtime is available

### "ActiveRecord::RecordNotFound"
**Solution**: Verify the record exists in the database or handle the error in code

## Getting Additional Help

### Resources

- **Rails Guides**: https://guides.rubyonrails.org/
- **Rails API Documentation**: https://api.rubyonrails.org/
- **Stack Overflow**: Tag your questions with `ruby-on-rails`
- **Ruby Forums**: https://www.ruby-forum.com/

### Reporting Bugs

If you believe you've found a bug in the application:

1. Check if the issue already exists in the issue tracker
2. Provide a clear description of the problem
3. Include steps to reproduce the issue
4. Share relevant error messages and logs
5. Specify your environment (OS, Ruby version, Rails version)

### Contributing

Before submitting issues or pull requests:

1. Read the CONTRIBUTING.md file (if available)
2. Ensure your code follows the project's style guidelines
3. Write tests for new features
4. Update documentation as needed

## Best Practices

- **Use version control**: Commit your changes frequently
- **Write tests**: Test-driven development helps prevent bugs
- **Keep dependencies updated**: Regularly update gems for security
- **Follow Rails conventions**: Stick to Rails best practices
- **Document your changes**: Write clear commit messages

## Emergency Procedures

### Rolling Back a Migration

```bash
rails db:rollback
```

### Restoring from Backup (Production)

```bash
heroku pg:backups:restore <backup-url> DATABASE_URL
```

### Force Restart (Heroku)

```bash
heroku restart --app your-app-name
```

## Support Channels

For project-specific questions:
- Open an issue in the repository
- Contact the development team
- Check the project documentation

For general Rails questions:
- Rails community forums
- Stack Overflow
- Ruby Discord/Slack communities
