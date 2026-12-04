# Configuration

Configuration is done via the Home Assistant UI. When adding a station subentry under the GasBuddy Virtual Hub, you will be presented with several options:

- **Manual**: Enter the GasBuddy Station ID directly.
- **Search by Home**: Uses your Home Assistant zone coordinates to find nearby stations.
- **Search by Postal Code**: Enter a specific Zip or Postal Code to find stations in that area.
- **Track Cheapest Nearby Gas**: Instead of a fixed station, follow whichever nearby station is currently cheapest for a fuel type and price type you choose (see [Cheapest Gas Tracker](#cheapest-gas-tracker)).

## Global Options (Virtual Hub)

By clicking **Configure** on the main **GasBuddy Virtual Hub** integration card, you can manage global settings that apply across all tracked stations:

- **FlareSolverr URL**: The URL to your FlareSolverr instance.
- **FlareSolverr timeout**: Timeout value in milliseconds.
- **Brand Price Adjustments**: YAML or JSON map for per-brand discounts or markups (see [Brand Price Adjustments](#brand-price-adjustments)).

## Station Options (Subentries)

Tracked gas stations are managed as **subentries** under the GasBuddy Virtual Hub. You can configure station-specific settings by clicking **Reconfigure** next to the specific station subentry under the Virtual Hub device/integration card:

- **Polling interval**: Polling frequency in seconds (default is `3600`).
- **Show per liter/gallon in unit of measure**: Standardizes price representation.
- **Show stations on map**: Enables rendering of stations on the Map panel (exposes `latitude` and `longitude` on the Station Name sensor).
- **Enable EV charging sensors**: Toggles dedicated EV charging sensors that report connector counts and charging power per connector type (see [Sensors](sensors.md) for details).
- **Fetch Gas Prices**: Toggles retrieving fuel prices for the station.
- **Display discounted price**: Toggles showing the discounted price as the state value of the sensor (applying brand adjustments).

## Cheapest Gas Tracker

The **Track Cheapest Nearby Gas** option creates an entry that follows the lowest-priced nearby station rather than a single fixed station. On every refresh it re-checks and updates to whichever nearby station is currently cheapest, so the sensor always reflects the best nearby price.

When you add or reconfigure it, choose:

- **Fuel type**: Regular, Midgrade, Premium, Diesel, E85, or UNL88.
- **Price type**:
    - **Best**: the lowest of the available credit, cash, and deal prices.
    - **Credit**: the standard posted (credit) price.
    - **Cash**: the cash price.
    - **Deal/GasBuddy Pay**: the GasBuddy Pay / deal price.
- **Show stations on map**: Optionally expose `latitude` and `longitude` attributes on the Station Name sensor.

Leave the postal code blank to search around your Home Assistant home coordinates, or enter a specific Zip/Postal Code to track the cheapest station in that area.

You can optionally configure inclusion and exclusion filters to restrict tracking to specific brands or stations.

## Brand Price Adjustments

You can configure price adjustments (e.g. discounts or markups) per brand when setting up the cheapest station or configuring the integration options for any tracked station. These adjustments apply when determining which station is cheapest or show up as the `discounted_price` attribute on the price sensors. By default, the reported state remains the actual retail price at the pump.

If you want the sensor state value itself to show the discounted price, enable the **Display discounted price** option in the station's reconfigure screen.

Specify adjustments as a YAML or JSON map, where the key is either the brand name (case-insensitive) or the brand ID, and the value is the adjustment amount (a negative number for a discount, or positive for a markup).

!!! important "Adjustment Units"
    The adjustment value must use the same unit as the station's raw price before any metric conversions:

    - For dollar-based stations (e.g. USD/gallon), use dollar amounts (e.g., `-0.10` for $0.10).
    - For cents-based stations (e.g. CAD/cents-per-liter), use cents (e.g., `-5.0` for a 5¢ discount).

For example, if you receive a $0.10 discount at Walmart and a $0.05 discount at Costco (on a US/dollar-based station):

```yaml
Walmart: -0.10
Costco: -0.05
```

For Canadian/metric stations where prices are retrieved in cents-per-liter (e.g. a 5¢ per liter discount at Costco):

```yaml
Costco: -5.0
```

This ensures a Walmart station with a posted price of $3.50 will be compared as $3.40 (or reported as $3.40 state value if the discount display toggle is active), while also exposing the `discounted_price` attribute as `3.40`.
