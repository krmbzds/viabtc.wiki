## Configurable Parameters

- http_base_url
- ws_base_url
- faraday_response
- faraday_adapter

## Example Configuration

```rb
ViaBTC.configure do |config|
  config.http_base_url = 'http://localhost:18080'
  config.ws_base_url = 'ws://localhost:18090'
  config.faraday_response = :logger
  config.faraday_adapter = :net_http
end
```