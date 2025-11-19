# Dashboard Service

A modern social networking platform built with Ruby on Rails, featuring user authentication, microblogging, and social interactions.

## Overview

Dashboard Service is a full-featured web application that enables users to:
- Create and manage accounts with secure authentication
- Share microposts with images
- Follow and interact with other users
- Manage their profile and settings
- Reset passwords and activate accounts via email

## Features

- **User Authentication**: Secure signup, login, and session management
- **Account Management**: Email activation and password reset functionality
- **Microposts**: Share short messages with optional image attachments
- **Social Features**: Follow/unfollow users and view activity feeds
- **User Profiles**: Customizable profiles with follower/following statistics
- **Admin Panel**: Administrative controls for user management
- **Responsive Design**: Bootstrap-based UI that works on all devices

## Technology Stack

- **Framework**: Ruby on Rails 7.0.4
- **Ruby Version**: 3.1.2
- **Database**: SQLite3 (development/test), PostgreSQL (production)
- **Authentication**: bcrypt for secure password hashing
- **File Storage**: Active Storage with AWS S3 support
- **Frontend**: Bootstrap, Turbo, Stimulus
- **Testing**: Minitest with Capybara for integration tests

## Prerequisites

- Ruby 3.1.2
- Bundler
- SQLite3 (for development)
- PostgreSQL (for production)
- Node.js and Yarn (for asset compilation)

## Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dashboard-service
   ```

2. **Install Ruby dependencies**
   ```bash
   bundle install
   ```

3. **Set up the database**
   ```bash
   rails db:migrate
   rails db:seed
   ```

4. **Start the development server**
   ```bash
   rails server
   ```

5. **Visit the application**
   
   Open your browser and navigate to `http://localhost:3000`

### Sample Users

After seeding the database, you can log in with:
- **Admin User**: `admin@example.com` / `password`
- Additional sample users are generated with random data

## Development

### Running Tests

```bash
# Run the full test suite
rails test

# Run specific test files
rails test test/models/user_test.rb

# Run tests with Guard (auto-run on file changes)
bundle exec guard
```

### Database Commands

```bash
# Reset the database
rails db:reset

# Roll back the last migration
rails db:rollback

# Check database status
rails db:migrate:status
```

## Configuration

### Environment Variables

For production deployment, configure the following environment variables:

- `DATABASE_URL`: PostgreSQL database connection string
- `SECRET_KEY_BASE`: Rails secret key for session encryption
- `AWS_ACCESS_KEY_ID`: AWS access key for S3 storage (optional)
- `AWS_SECRET_ACCESS_KEY`: AWS secret key for S3 storage (optional)
- `AWS_REGION`: AWS region for S3 bucket (optional)
- `AWS_BUCKET`: S3 bucket name for image storage (optional)

### Email Configuration

Update `config/environments/production.rb` with your SMTP settings for:
- Account activation emails
- Password reset emails

## Deployment

### Heroku Deployment

1. **Create a Heroku app**
   ```bash
   heroku create your-app-name
   ```

2. **Add PostgreSQL**
   ```bash
   heroku addons:create heroku-postgresql:mini
   ```

3. **Deploy the application**
   ```bash
   git push heroku main
   ```

4. **Run migrations**
   ```bash
   heroku run rails db:migrate
   heroku run rails db:seed
   ```

5. **Open the application**
   ```bash
   heroku open
   ```

### Production Considerations

- Configure SendGrid or another email service for transactional emails
- Set up AWS S3 for image storage in production
- Enable SSL/TLS for secure connections
- Configure proper logging and monitoring
- Set up regular database backups

## API Endpoints

The application provides a RESTful API structure:

- `GET /` - Home page with feed
- `GET /signup` - User registration
- `GET /login` - User login
- `POST /login` - Create session
- `DELETE /logout` - Destroy session
- `GET /users` - User index
- `GET /users/:id` - User profile
- `PATCH /users/:id` - Update user
- `DELETE /users/:id` - Delete user
- `POST /microposts` - Create micropost
- `DELETE /microposts/:id` - Delete micropost
- `POST /relationships` - Follow user
- `DELETE /relationships/:id` - Unfollow user

## Project Structure

```
dashboard-service/
├── app/
│   ├── controllers/     # Request handlers
│   ├── models/          # Database models
│   ├── views/           # HTML templates
│   ├── helpers/         # View helpers
│   ├── mailers/         # Email templates
│   └── assets/          # CSS, JS, images
├── config/              # Application configuration
├── db/                  # Database migrations and seeds
├── test/                # Test suite
└── public/              # Static files
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Testing

The application includes comprehensive test coverage:
- **Model tests**: Validation and business logic
- **Controller tests**: Request handling and responses
- **Integration tests**: End-to-end user workflows
- **System tests**: Browser-based feature testing

## License

See [LICENSE.md](LICENSE.md) for details.

## Support

For issues, questions, or contributions, please open an issue in the repository or contact the development team.
