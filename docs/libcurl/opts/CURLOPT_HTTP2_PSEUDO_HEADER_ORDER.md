---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Title: CURLOPT_HTTP2_PSEUDO_HEADER_ORDER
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

CURLOPT_HTTP2_PSEUDO_HEADER_ORDER - order of the HTTP/2 request pseudo-header fields

# SYNOPSIS

~~~c
#include <curl/curl.h>

CURLcode curl_easy_setopt(CURL *handle, CURLOPT_HTTP2_PSEUDO_HEADER_ORDER, char *order);
~~~

# DESCRIPTION

Pass a pointer to a null-terminated string of four letters, each once, naming
the order of the request pseudo-header fields on HTTP/2 and HTTP/3: `m` for
:method, `a` for :authority, `s` for :scheme and `p` for :path. For example
`masp` sends :method, :authority, :scheme, :path. A field a request does not
have is left out. The string is copied; pass NULL to restore libcurl's own.

# DEFAULT

NULL: "msap", :method, :scheme, :authority, :path.

# %PROTOCOLS%

# EXAMPLE

~~~c
int main(void)
{
  CURL *curl = curl_easy_init();
  if(curl) {
    curl_easy_setopt(curl, CURLOPT_URL, "https://example.com");
    curl_easy_setopt(curl, CURLOPT_HTTP2_PSEUDO_HEADER_ORDER, "masp");
    curl_easy_perform(curl);
  }
}
~~~

# %AVAILABILITY%

# RETURN VALUE

curl_easy_setopt(3) returns a CURLcode indicating success or error.

CURLE_BAD_FUNCTION_ARGUMENT means the string is not four letters naming each
field once; CURLE_NOT_BUILT_IN means libcurl has neither HTTP/2 nor HTTP/3
support.
