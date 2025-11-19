# Dashboard Service

A full-featured web application built with Ruby on Rails that provides user management, content posting, and social networking capabilities.

## Overview

Dashboard Service is a modern web application that allows users to:
- Create and manage user accounts with secure authentication
- Post and share content (microposts) with other users
- Follow other users and view their activity feeds
- Manage user profiles with avatar images
- Reset passwords via email
- Activate accounts through email verification

## Features

- **User Authentication**: Secure login system with session management and remember-me functionality
- **User Profiles**: Customizable profiles with avatar support via Active Storage
- **Microposts**: Create, view, and delete short-form content posts
- **Social Features**: Follow/unfollow users and view personalized activity feeds
- **Account Management**: Email-based account activation and password reset
- **Pagination**: Efficient browsing of users and posts with will_paginate
- **Responsive Design**: Bootstrap-powered UI that works on all devices
- **Image Processing**: Upload and display images with automatic resizing

## Requirements

- Ruby 3.1.2
- Rails 7.0.4
- SQLite3 (development/test)
- PostgreSQL (production)
- Bundler
- ImageMagick (for image processing)

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd dashboard-service
```

### 2. Install Ruby and dependencies

Ensure you have Ruby 3.1.2 installed. You can use a version manager like RVM or rbenv:

```bash
# Using RVM
rvm install 3.1.2
rvm use 3.1.2

# Using rbenv
rbenv install 3.1.2
rbenv local 3.1.2
```

### 3. Install Bundler and gems

```bash
gem install bundler
bundle config set --local without 'production'
bundle install
```

### 4. Database setup

```bash
rails db:migrate
rails db:seed
```

### 5. Run the development server

```bash
rails server
```

Visit `http://localhost:3000` in your browser to see the application.

## Testing

Run the full test suite:

```bash
rails test
```

For continuous testing during development:

```bash
bundle exec guard
```

## Development

### Database

- **Development/Test**: SQLite3
- **Production**: PostgreSQL

To reset the database:

```bash
rails db:reset
```

### Sample Data

The seed file creates sample users and microposts for development:

```bash
rails db:seed
```

## Deployment

### Heroku

The application is configured for deployment to Heroku:

1. Create a new Heroku app:
```bash
heroku create
```

2. Deploy the application:
```bash
git push heroku main
```

3. Run migrations:
```bash
heroku run rails db:migrate
```

4. Seed the database (optional):
```bash
heroku run rails db:seed
```

### Production Configuration

For production deployment, ensure you configure:
- PostgreSQL database
- AWS S3 for image storage (via Active Storage)
- SendGrid for email delivery
- Environment variables for secrets and API keys

## API Endpoints

The application provides RESTful routes for:
- `/users` - User management
- `/microposts` - Content posting
- `/relationships` - Follow/unfollow functionality
- `/account_activations` - Email verification
- `/password_resets` - Password recovery

See `config/routes.rb` for complete routing information.

## License

See [LICENSE.md](LICENSE.md) for details.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## Support

For issues, questions, or contributions, please open an issue on the project repository.
