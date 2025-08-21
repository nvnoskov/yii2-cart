# Welcome to yii2-cart

Thank you for your interest in contributing to the yii2-cart project! This guide is designed to help newcomers get started quickly and effectively.

## About yii2-cart

yii2-cart is a Yii2 component for managing abandoned shopping carts in e-commerce applications. It provides functionality to track, manage, and recover abandoned shopping carts to help improve conversion rates.

## Getting Started

### Prerequisites

- PHP 5.4 or higher
- Yii2 framework
- Composer

### Installation for Development

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```
   git clone https://github.com/YOUR-USERNAME/yii2-cart.git
   ```
3. Add the original repository as upstream:
   ```
   git remote add upstream https://github.com/nvnoskov/yii2-cart.git
   ```
4. Install dependencies:
   ```
   composer install
   ```

## Project Structure

- `/components` - Core component classes
  - `Cart.php` - Main cart functionality
  - `PositionTrait.php` - Trait for cart positions
- `/migrations` - Database migrations
- `/models` - Data models
- `Module.php` - Main module class

## Development Workflow

1. Create a new branch for your feature or bugfix:
   ```
   git checkout -b feature/your-feature-name
   ```
   or
   ```
   git checkout -b fix/issue-you-are-fixing
   ```

2. Make your changes, following the coding standards

3. Write or update tests if necessary

4. Commit your changes with a descriptive commit message:
   ```
   git commit -m "Add feature: description of your changes"
   ```

5. Push your branch to your fork:
   ```
   git push origin feature/your-feature-name
   ```

6. Create a pull request from your fork to the main repository

## Coding Standards

- Follow PSR-4 for autoloading
- Follow Yii2 coding style (based on PSR-2)
- Use meaningful variable and method names
- Add comments for complex logic
- Keep methods focused on a single responsibility

## Testing

Currently, the project doesn't have automated tests. If you're adding a new feature, consider adding tests to ensure functionality works as expected.

## Documentation

When adding new features or making significant changes:

1. Update the README.md if necessary
2. Add inline documentation to your code
3. Consider updating or creating wiki pages if applicable

## Getting Help

If you need help or have questions:

1. Check existing [issues](https://github.com/nvnoskov/yii2-cart/issues) to see if your question has been answered
2. Create a new issue with a clear description of your problem or question
3. Contact the maintainer: StranNik (nvnoskov@gmail.com)

## Reporting Bugs

When reporting bugs, please include:

1. A clear description of the bug
2. Steps to reproduce
3. Expected behavior
4. Actual behavior
5. Screenshots if applicable
6. Your environment details (PHP version, Yii2 version, etc.)

Thank you for contributing to yii2-cart!