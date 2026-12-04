# Services & Examples

## Services

The following services are available:

| Service | Description | Arguments |
| :--- | :--- | :--- |
| `gasbuddy.lookup_gps` | Lookup prices using GPS coordinates from a list of entities (e.g., `device_tracker` or `person`). | `entity_id` (Required), `limit` (Optional, 1-99), `solver` (Optional) |
| `gasbuddy.lookup_zip` | Lookup prices via ZIP/Postal code. | `zipcode` (Required), `limit` (Optional, 1-99), `solver` (Optional) |
| `gasbuddy.ev_lookup_gps` | Lookup nearby EV stations using GPS coordinates from a list of entities. | `entity_id` (Required), `limit` (Optional, 1-99), `radius` (Optional), `solver` (Optional) |
| `gasbuddy.ev_lookup_zip` | Lookup nearby EV stations via ZIP/Postal code. | `zipcode` (Required), `limit` (Optional, 1-99), `radius` (Optional), `solver` (Optional) |
| `gasbuddy.clear_cache` | Clear the cache for specific device(s). | `device_id` (Required) |

## National Average Price / Trends

Although the integration's standard sensors track specific physical stations, you can create a template sensor to track the national average gas price (or other regional trends) using the `gasbuddy.lookup_zip` service.

Add a trigger-based template sensor to your `configuration.yaml` (adjusting the postal code and polling interval to your preference):

### United States Example

```yaml
template:
  - trigger:
      - platform: time_pattern
        hours: "/6" # Fetch data every 6 hours
    action:
      - action: gasbuddy.lookup_zip
        data:
          zipcode: "12345" # Replace with your US zip code
        response_variable: gasbuddy_data
    sensor:
      - name: "National Average Gas Price"
        unique_id: national_average_gas_price
        state: >
          {{ (gasbuddy_data.trend | selectattr('area', 'eq', 'United States') | first).average_price }}
        unit_of_measurement: "USD/gal"
        attributes:
          lowest_price: >
            {{ (gasbuddy_data.trend | selectattr('area', 'eq', 'United States') | first).lowest_price }}
```

### Canada Example

```yaml
template:
  - trigger:
      - platform: time_pattern
        hours: "/6" # Fetch data every 6 hours
    action:
      - action: gasbuddy.lookup_zip
        data:
          zipcode: "M5V 2T6" # Replace with your Canadian postal code
        response_variable: gasbuddy_data
    sensor:
      - name: "Canada National Average Gas Price"
        unique_id: canada_national_average_gas_price
        state: >
          {{ ((gasbuddy_data.trend | selectattr('area', 'eq', 'Canada') | first).average_price / 100) | round(3) }}
        unit_of_measurement: "CAD/L"
        attributes:
          lowest_price: >
            {{ ((gasbuddy_data.trend | selectattr('area', 'eq', 'Canada') | first).lowest_price / 100) | round(3) }}
```
