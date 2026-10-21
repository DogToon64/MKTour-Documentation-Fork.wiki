Human-readable documentation of the Mario Kart Tour 4.0.0 client/server protocol, recovered by static
analysis of a runtime il2cpp dump (no servers were contacted; all from local copies of the game files).
The machine-usable schemas and the endpoint map live in the MKTour-Server repository (`protos/`,
`data/endpoints_map.csv`).

| Page | Contents |
|---|---|
| [Hosts and Server Configuration](Hosts-and-Server-Configuration) | Server hosts and `SakashoServerConfig` (API host, web-view host, CommonKey, environment 99); Pia/Izumo pvp + NAT-check hosts; what comes from the server vs. the binary. |
| [Auth and Security Flow](Auth-and-Security-Flow) | The two auth systems and the exact sequence a server must satisfy: Nintendo BaaS signed-JWT login -> session token -> `X-Sks-*` headers; the Play Integrity flow and the `SksV2SecurityVerifyPlayIntegrityJWT -> /v3/daily_bonus/update_daily_bonus` finding. |
| [Boot Sequence](Boot-Sequence) | BootScene to main menu: `SakashoDirector.routineInitialize` order, the 25 init subtasks and the endpoints each reaches, and the minimum a server must answer to reach the menu. |
| [Izumo Client Key](Izumo-Client-Key) | Notes on `create_client_key` and how the key flows into Pia (`IzumoNetworkSetting_SetClientKey`) for the pvp login. Notes only; open questions listed. |

Addresses in these pages are `libil2cpp.so` virtual addresses (dump rebased to base 0). Findings are marked
with confidence and `UNKNOWN` where the evidence did not resolve.
