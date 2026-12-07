---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Title: CURLOPT_HTTP1_CONNECTION_IN_PLACE
Section: 3
Source: libcurl
Protocol:
  - HTTP
See-also:
  - CURLOPT_HTTPHEADER (3)
  - CURLOPT_HTTP_VERSION (3)
Added-in: 8.19.0
---

# NAME

CURLOPT_HTTP1_CONNECTION_IN_PLACE - send a custom Connection: header where it is

# SYNOPSIS

~~~c
#include <curl/curl.h>

CURLcode curl_easy_setopt(CURL *handle, CURLOPT_HTTP1_CONNECTION_IN_PLACE, long onoff);
~~~

# DESCRIPTION

Pass a long set to 1 to send a custom `Connection:` header of
CURLOPT_HTTPHEADER(3) on an HTTP/1 request where it is in the list, among the
other custom headers, as any other header. libcurl otherwise sends it last,
with the tokens of its own merged into it; when it has any (`TE`, `Upgrade`,
`HTTP2-Settings`), it still does.

# DEFAULT

0

# %PROTOCOLS%

# EXAMPLE

~~~c
int main(void)
{
  CURL *curl = curl_easy_init();
  if(curl) {
    curl_easy_setopt(curl, CURLOPT_URL, "https://example.com");
    struct curl_slist *list = curl_slist_append(NULL, "Connection: keep-alive");
    list = curl_slist_append(list, "Accept: */*");
    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, list);
    curl_easy_setopt(curl, CURLOPT_HTTP1_CONNECTION_IN_PLACE, 1L);
    curl_easy_perform(curl);
  }
}
~~~

# %AVAILABILITY%

# RETURN VALUE

curl_easy_setopt(3) returns a CURLcode indicating success or error.

CURLE_OK (0) means everything was OK, non-zero means an error occurred, see
libcurl-errors(3).
