# Weather MCP Server

A Model Context Protocol (MCP) server that provides weather forecasts and alerts using the National Weather Service API.

## Features

- Get weather forecasts by latitude/longitude
- Get active weather alerts by US state

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Run the server:

```bash
python weather.py
```

## Tools

### get_forecast
Get weather forecast for a location.

**Parameters:**
- `latitude` (float): Latitude of the location
- `longitude` (float): Longitude of the location

### get_alerts
Get weather alerts for a US state.

**Parameters:**
- `state` (str): Two-letter US state code (e.g. CA, NY)
