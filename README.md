# Tranzila Payment Gateway for Shopware 6

A Shopware 6 plugin that integrates [Tranzila](https://www.tranzila.com/) payment gateway using an iframe-based approach for secure credit card processing.

## Features

- **Iframe-based Payment**: Secure payment processing through Tranzila's iframe integration
- **Customizable Appearance**: Configure button colors, background colors, text colors, and button labels
- **Multi-language Support**: Supports English (en-GB) and German (de-DE) translations
- **Asynchronous Payment Handling**: Properly handles payment callbacks and order status updates

## Requirements

- Shopware 6.x
- A Tranzila merchant account with a terminal name

## Installation

### Via Composer (Recommended)

```bash
composer require swag/slox_sw6_tranzila_payment
```

### Manual Installation

1. Download or clone this repository
2. Copy the `slox_sw6_tranzila_payment` folder to `custom/plugins/` in your Shopware 6 installation
3. Run the following commands:

```bash
bin/console plugin:refresh
bin/console plugin:install --activate slox_sw6_tranzila_payment
bin/console cache:clear
```

## Configuration

After installation, configure the plugin in the Shopware Administration:

1. Navigate to **Settings > System > Plugins**
2. Find "Tranzila Payment" and click on the three-dot menu
3. Select **Config**

### Terminal Configuration

| Setting | Description |
|---------|-------------|
| Terminal name | Your Tranzila terminal name (required) |

### Iframe Configuration

| Setting | Description |
|---------|-------------|
| Payment button text | The text displayed on the payment button (default: "Submit Order") |
| Payment button color | Color of the payment button |
| Background color | Background color of the payment iframe |
| Text color | Text color within the payment iframe |

## Usage

1. Enable the payment method in **Settings > Shop > Payment Methods**
2. Assign the payment method to your desired sales channels
3. Customers will be redirected to the Tranzila payment iframe during checkout

## Support

For support, feature requests, or bug reports:

- **Email**: akshay@cadnative.com
- **GitHub Issues**: [Create an issue](https://github.com/akshaynikhare/slox_sw6_tranzila_payment/issues)

## Author

**Akshay Nikhare**
- GitHub: [@akshaynikhare](https://github.com/akshaynikhare)
- Email: akshay@cadnative.com

## License

This project is released under the [Unlicense](LICENSE) - free and unencumbered software released into the public domain.

## Changelog

### v1.1.3
- Current stable release
- Iframe-based Tranzila payment integration
- Customizable payment iframe appearance
