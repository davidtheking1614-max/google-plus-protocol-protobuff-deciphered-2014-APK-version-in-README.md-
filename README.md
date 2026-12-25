# Google+ 4.3.1 (versionCode 413076429): corrections and additions
 
From static analysis of classes.dex. Nothing here was tested against a running client.
Companion files: `gplus431.proto` (schemas) and `rpc_map.tsv` (127 methods -> request/response).
 
## Corrections to the README
 
| README says | Code says | Where |
|---|---|---|
| plusi requests send X-Mobile-Google-Client / -Version / -Features | They don't. Those belong to `Lbrf`, used by `Lbrj` and `Ladd` with `GoogleLogin auth=` | `Ldwu.a` vs `Lbrf.a` |
| Client tag `android_gplus` in apiHeader | apiHeader has no such tag. That string is set inside specific ops (`Laao`, `Labb`, `Lacu`, `Ladp`, `Lyn`, `Lyo`) | `Ldwx.a` |
| apiHeader hex `10011a0f...2a00` | Generic header sets only field 3 (client info). See below | `Ldww.h`, `Ldwx.a` |
| Batch URL under /plusi/v3/ozInternal/batch | `https://www.googleapis.com/batch` | `Ldwt.<init>`, `Ldwx.a` |
| getsimpleprofile body is `Lfnm` (hex `0a0a3132...`) | Request is `Leoz{1: apiHeader, 2: Lfot{1: string, 2-6: bool}}`. The sample would parse the id as apiHeader | constructor of `Lzt` |
| postactivity class is `Labp` | `Labp`, `Laci` and `Lxt` all use it | constructors |
| Protobuf layout of getactivities needs live capture | Recovered below | `Lyu` |
| Error details are (implicitly) text | Parsed as protobuf `Lehw` | `Ldwv` |
 
## Headers on plusi RPCs (`Ldwu.a`)
 
    Content-Type: application/x-protobuf
    Accept-Encoding: gzip
    Accept-Language: <Locale.toString(), e.g. en_US>
    User-Agent: com.google.android.apps.plus/413076429 (Linux; U; Android <rel>; <locale>; <model>; Build/<id>) (gzip)
    Authorization: Bearer <token>
    X-Auth-Time: <long, token time>
    X-Google-Backend-Override: <only if configured>
 
With the G+ SDK context (`Ldxh`): UA gains `; G+ SDK/<ver>;` and `X-Container-Url` is added.
 
## Background method names (`Ldwx`)
 
When the request comes from background sync (`Ldxm.d`), the path gets a `background` suffix
(e.g. `getactivitiesbackground`) for: getmobileexperiments, registerdevice, fetchnotifications,
fetchnotificationscount, getphotossettings, getsimpleprofile, getmobilesettings,
loadblockedpeople, loadpeople, loadsocialnetwork, getactivities, getvolumecontrols,
readcollectionsbyid, syncuserhighlights. A server must route both names.
 
## apiHeader
 
Every one of the 127 requests has `1: apiHeader (M_ell)`; every response has `1: apiHeader (M_elm)`.
 
    M_ell.3 = M_hlq {
      9:  string  page gaia id (only when the account is a Plus Page)
      10: int32   versionCode 413076429
      13: string  only if configured
      14: {1: 2 or 3 (screen class), 2: 1 (100 with G+ SDK), 3: 2, 4: 100 or 50}
      16: {1: 4, 2: 3, 3: 1}   # from versionName
    }
 
## getactivities
 
Request `M_enn{1: header, 2: M_fxh}`
 
- `M_fxh.1` (view, M_gid)
  - 1: view type. Internal mode 0->5, 1->16, 2 or 3->1, 4->18
  - 2: 2 when a stream key / id is supplied in mode 0 or 3, else 1
  - 3, 28: strings from the op arguments
  - 4: stream key with a leading `f.` stripped
  - 6: max results (default 10)
  - 8+: feature lists and flags (see `Lyu.b`)
- `M_fxh.2`: continuation token from the previous response
- `M_fxh.12`: resume bytes
 
Response `M_eno{1: header, 2: M_gey{1: M_gib}}`
 
- `M_gib.2`: next continuation token
- `M_gib.8`: repeated stream items (`M_hky`): field 1 = item type, 1002 = activity
- the activity (`M_gik`) is protobuf extension 33558957 on `M_hky` (an earlier version of this
  file called `M_hky` the activity and omitted extensions)
- `M_gik`: 9 activity_id, 17 author_id, 6 created, 138 title, 140 annotation
  (`M_gxl{1: repeated M_gxk{1: type, 2: text}}`); more names in `field_names.tsv`
- `M_gib.10`: resume bytes
 
Minimal example, built with the compiled schema (the real client sends many more fields):
 
    0a1b1a1950cd97fcc4017208080210011802206482010608041003180112080a040801300a1200
 
## Batch (`Ldwt.l_`), LF line endings
 
    --MultiPartRequest
    Content-Type: application/http
    Content-ID: <item:0>
 
    POST /plusi/v3/ozInternal/<method>
    Content-Type: application/x-protobuf
    Content-Length: <n>
 
    <bytes>
 
    --MultiPartRequest--
 
The inner request line has no `HTTP/1.1`. The response parser expects
`Content-ID: <response-item:N>`, `HTTP/1.1 <code> <text>` and `Content-Length: <n>` per part.
 
## Upload
 
`POST /upload/plusi/v3/ozInternal/uploadmedia?uploadType=multipart`,
`multipart/related; boundary=onetwothreefourfivesixseven`: a protobuf part (`M_euy`, binary)
followed by the media part (`image/jpeg`). Builder: `Laas`.
 
## Errors
 
`M_ehw{1: M_ehx{1: int32 code, 2: string message, 3: repeated M_ehy}}`
`M_ehy`: 1 message, 2 domain, 3 reason, 7 debugInfo.
 
`reason` selects the client behaviour: INVALID_CREDENTIALS, FORBIDDEN, NOT_FOUND, INVALID_VALUE,
SERVICE_UNAVAILABLE, INVALID_ACTION_TOKEN, PERMISSION_ERROR, NETWORK_ERROR, OUT_OF_BOX_REQUIRED,
APP_UPGRADE_REQUIRED, and others (table in `Ldxg`).
 
## Redirecting the app (open question)
 
There are two URL-config implementations: `Ldxk` (hardcoded, HTTPS host) bound by `RpcModule`,
and `Lbrc` (preference-driven, supports remote config) bound by `Lbuz`. I did not determine which
binding wins at runtime. Plan on HTTPS. If patching the DEX, keep the string table sorted and
fix checksums.
 
## Still unknown
 
- Meanings of most obfuscated fields and enum values
- `M_hgc` is incomplete (custom serializer)
- Request gzip, certificate pinning, GCM payloads
- Whether Play Services will still issue tokens for the plus.* scopes. Probably not for a dead
  service, so expect to have to patch the token path (`Ldwq`)
 
