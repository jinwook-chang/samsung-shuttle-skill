---
name: samsung-shuttle
description: Check Samsung commuter shuttle schedules on shuttle-go.com. Use when Codex needs to look up Samsung shuttle routes, departure or arrival times, nearby stops, campus endpoints, or next available shuttles for Samsung Electronics, Samsung Display, Samsung SDI, SEMES, or related ShuttleGo-supported workplaces.
---

# Samsung Shuttle

## Overview

Use `https://shuttle-go.com/` as the live source of truth for Samsung shuttle times. Schedules are time-sensitive, so always verify in the browser instead of relying on memory or prior results.

## Required Tooling

Prefer direct ShuttleGo API calls. Use Chrome only as a fallback when the API shape changes, an endpoint fails, or a visual check is needed.

Public API base:

```text
https://cloud-api.shuttle-go.com
```

Core endpoints:

- `GET /api/sites`
- `GET /api/search?q=<place query>`
- `GET /api/shuttle/day-types?site_id=<site_id>`
- `GET /api/shuttle/endpoint-options?site_id=<site_id>&day_type=<day_type>&direction=<depart|arrive>&resolve_selected=1&selected_endpoints=<endpoint name>`
- `GET /api/shuttle/depart/options?...`
- `GET /api/shuttle/arrive/options?...`
- `GET /api/route/<route_id>/variant-detail?departure_time=<HH:MM>`

## Workflow

1. Resolve the workplace with `GET /api/sites`. Common options include:
   - `삼성전자(기흥/화성)`
   - `삼성전자(온양/천안)`
   - `삼성전자(수원)`
   - `삼성디스플레이(아산)`
   - `삼성SDI(천안)`
   - `삼성전자(구미)`
   - `삼성전자(광주)`
   - `삼성SDI(기흥)`
   - `세메스`
   - `삼성전자(우면/서울대)`
   - `삼성전자(평택)`
   - `삼성전자(CS아카데미)`
   - `삼성디스플레이(기흥SDR)`
   - `삼성SDI(동탄)`
2. Resolve the place with `GET /api/search?q=<query>`. Use the first result only when it clearly matches the user's place.
3. Resolve the day type with `/api/shuttle/day-types`. For Samsung Suwon, the current day type is `weekday`.
4. Resolve endpoint filtering with `/api/shuttle/endpoint-options`.
   - For 출근 toward a workplace, use `direction=depart`.
   - If the user says `디지털시티`, pass `selected_endpoints=디지털시티` and use the returned `resolved_selected_endpoints` value in route option queries.
5. Query route options.
   - Use `출발 시각 기준` when the user asks for buses after a time.
   - Use `도착 시각 기준` when the user asks to arrive by a time.
   - If the user says "now", use the current local time shown by the site or the user's current timezone context.
6. Use `/api/route/<route_id>/variant-detail?departure_time=<HH:MM>` to verify stop-level ETA and full timetable for first/last bus answers.
7. Report the result with the exact query context: workplace, direction, selected place, day/time basis, endpoint filter, and the route times shown.

Route options query parameters:

```text
/api/shuttle/depart/options
  ?site_id=<site_id>
  &lat=<place y>
  &lng=<place x>
  &place_name=<place_name>
  &place_source=search
  &search_source=manual_search
  &client_action_id=<any stable request id>
  &day_type=<day_type>
  &time_basis=depart_at
  &search_mode=time
  &max_distance_km=3
  &use_endpoint_filter=1
  &place_id=<place id>
  &address_name=<address_name>
  &road_address_name=<road_address_name>
  &category_name=<category_name>
  &time=<HH:MM>
  &selected_endpoints=<resolved endpoint id or selected endpoint name>
```

## Reading Results

When routes are available, capture:

- route name or number
- boarding stop and walking distance, if shown
- departure time
- arrival time or duration, if shown
- destination or endpoint
- any transfer, stop, or exception text shown in the card

If no route is available, quote the site's closest useful message, such as the last departure time or that no shuttle is available for the selected time. Do not turn a no-route result into a definitive all-day schedule absence unless the site explicitly says so.

## Response Style

Answer in Korean when the user asks in Korean. Keep the answer short and operational:

- Start with the next usable shuttle or "없음" result.
- Include the query context in one line.
- Include 2-5 upcoming options when the site shows multiple useful candidates.
- Mention uncertainty only when the site is ambiguous, results are unavailable, or the searched place had multiple plausible matches.

Example:

```text
강남역 2호선 -> 삼성전자(수원) 디지털시티, 평일 07:00 이후 출발 기준:
1. 07:12 출발, 08:05 도착, 강남A 노선
2. 07:28 출발, 08:19 도착, 강남B 노선

출처: shuttle-go.com에서 방금 확인.
```
