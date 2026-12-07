---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Title: CURLOPT_HTTP2_SETTINGS
Section: 3
Source: libcurl
Protocol:
  - HTTP
See-also:
  - CURLOPT_HTTP2_CONNECTION_WINDOW (3)
  - CURLOPT_HTTP_VERSION (3)
Added-in: 8.19.0
---

# NAME

CURLOPT_HTTP2_SETTINGS - SETTINGS a new HTTP/2 connection sends

# SYNOPSIS

~~~c
#include <curl/curl.h>

CURLcode curl_easy_setopt(CURL *handle, CURLOPT_HTTP2_SETTINGS, char *settings);
~~~

# DESCRIPTION

Pass a pointer to a null-terminated string naming the SETTINGS frame a new
HTTP/2 connection sends in its connection preface: `id:value` entries, the
setting's identifier and value in decimal, separated by semicolons, in the
order they are to be sent. For example `1:65536;2:0;4:6291456;6:262144` sends
SETTINGS_HEADER_TABLE_SIZE 65536, SETTINGS_ENABLE_PUSH 0,
SETTINGS_INITIAL_WINDOW_SIZE 6291456 and SETTINGS_MAX_HEADER_LIST_SIZE 262144,
in that order. libcurl sends nothing else in that frame.

The receive window of each stream on the connection is then the
SETTINGS_INITIAL_WINDOW_SIZE the string names (65535 when it names none), and
libcurl does not grow it; a transfer rate limit can still lower it.

The string is copied. Pass NULL to restore libcurl's own SETTINGS. It applies
to connections made after it is set.

# DEFAULT

NULL: libcurl sends SETTINGS_MAX_CONCURRENT_STREAMS,
SETTINGS_INITIAL_WINDOW_SIZE and SETTINGS_ENABLE_PUSH.

# %PROTOCOLS%

# EXAMPLE

~~~c
int main(void)
{
  CURL *curl = curl_easy_init();
  if(curl) {
    curl_easy_setopt(curl, CURLOPT_URL, "https://example.com");
    curl_easy_setopt(curl, CURLOPT_HTTP2_SETTINGS,
                     "1:65536;2:0;4:6291456;6:262144");
    curl_easy_perform(curl);
  }
}
~~~

# %AVAILABILITY%

# RETURN VALUE

curl_easy_setopt(3) returns a CURLcode indicating success or error.

CURLE_BAD_FUNCTION_ARGUMENT means the string is malformed or has more than
sixteen entries; CURLE_NOT_BUILT_IN means libcurl has no HTTP/2 support.
