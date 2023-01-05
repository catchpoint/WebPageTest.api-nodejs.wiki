Test specs allow any Test Result coming from either `results` command directly or from sync tests with `--poll` or `--wait` options to be asserted by comparing the actual result with expected results defined by a spec JSON string or file.

## JSON Test Specs

Specs are defined following Test Results JSON output whereas `response.data` tree structure returned from `results` command is traversed and all matching leaves from test **specs** definition are compared. e.g.:

`testspecs.json`:
```javascript
{
  "median": {
    "firstView": {
      "requests": 20,
      "render": 400,
      "loadTime": 3000,
      "score_gzip": {
        "min": 90
      }
    }
  }
}
```

By running:
```bash
$ webpagetest test http://staging.example.com --first --poll --specs testspecs.json
```
After tested and returning the following test results:
```javascript
{
  "response": {
    ...
    "data": {
    ...
      "median": {
        "firstView": {
          ...
          "requests": 15
          "render": 500,
          "loadTime": 2500,
          "score_gzip": 70
          ...
        }
      }
    }
  ...
  }
}
```
It is compared to `testspecs.json` and the output would be:
```shell
WebPageTest
    ✓ median.firstView.requests: 15 should be less than 20 
    1) median.firstView.render: 500 should be less than 400
    ✓ median.firstView.loadTime: 2500 should be less than 3000 
    2) median.firstView.score_gzip: 70 should be greater than 90

  2 passing (3 ms)
  2 failing
```
With exit status:
```shell
$ echo $?
2
```

### Comparison

By default all comparisons operations are \< (lower than), except when an object is informed with `min` and/or `max` values, in this case the operations used for comparison are \> (greater than) and \< (lower than) when both `min` and `max` are informed than a range comparison is used.

#### Examples
Lower than comparison
```javascript
{
  "median": {
    "firstView": {
      "render": 400
    }
  }
}
```
or
```javascript
{
  "median": {
    "firstView": {
      "render": {
        "max": 400
      }
    }
  }
}
```

Greater than comparison
```javascript
{ "median": { "firstView": {
  "score_gzip": { "min": 75 }
}}}
```

Range comparison
```javascript
{ "median": { "firstView": {
  "requests": { "min": 10, "max": 30 }
}}}
```

### Defaults
It is possible to optionally define default operations and label templates inside `defaults` property in the `specs` JSON file:
```javascript
{
  "defaults": {
    "suiteName": "Performance Test Suite for example.com",
    "text": ": {actual} should be {operation} {expected} for {metric}",
    "operation": ">"
  },
  "median": { "firstView": {
    "score_gzip": 80,
    "score_keep-alive": 80
  }}
}
```
Test suite name and specs texts will be used in the test output and both scores should be greater than 80 as follows:
```shell
Performance Test Suite for example.com
    1) 70 should be greater than 80 for median.firstView.score_gzip
    ✓ 100 should be greater than 80 for median.firstView.score_keep-alive

  1 passing (3 ms)
  1 failing
```

If `defaults` property is omitted, the following properties are used:
```javascript
  "defaults": {
    "suiteName": "WebPageTest",
    "text": "{metric}: {actual} should be {operation} {expected}",
    "operation": "<"
  }
```

### Finding Files using Regex
You might want to keep a budget on your individual external resources like app.js, app.css, particular font file and etc. you can do the same with Regex Matching here is an example.

```
"median": {
          "firstView": {
            "requests": {
              "find": [{
                  "key": "url",

                  "pattern": "^/assets/.*/.*/_next/static/.*/pages/_app.js$",
                  "spec": {
                    "objectSizeUncompressed": {
                      "max": 295400
                    }
                  }
                },
                {
                  "key": "url",

                  "pattern": "^/assets/.*/.*/_next/static/.*/pages/index.js$",
                  "spec": {
                    "objectSizeUncompressed": {
                      "max": 742400
                    }
                  }
                },
                {
                  "key": "url",

                  "pattern": "^/assets/.*/.*/_next/static/chunks/commons.*.js$",
                  "spec": {
                    "objectSizeUncompressed": {
                      "max": 1153533
                    }
                  }
                },
                {
                  "key": "url",

                  "pattern": "^/assets/.*/.*/_next/static/runtime/main-.*.js$",
                  "spec": {
                    "objectSizeUncompressed": {
                      "max": 17010
                    }
                  }
                },
                {
                  "key": "url",

                  "pattern": "^/assets/.*/.*/_next/static/chunks/commons.*.chunk.css$",
                  "spec": {
                    "objectSizeUncompressed": {
                      "max": 43200
                    }
                  }
                }
              ]
            }
          }
        }
```

### Text template tags
* **{metric}**: metric name, eg: _median.firstView.loadTime_
* **{actual}**: the value returned from the actual test results, eg: _300_
* **{operation}**: the long operation name, eg: _lower than_
* **{expected}**: the defined expected value, eg: _200_

### Operations
* **\<** → lower than
* **\>** → greater than
* **\<\>** → greater than and lower than (range)
* **=** → equal to

### Single overrides
Overriding individual specs labels is also possible by providing `text` in the spec object:
```javascript
{ "median": { "firstView": {
  "loadTime": {
    "text": "page load time took {actual}ms and should be no more than {expected}ms",
    "max": 3000
  }
}}}
```
Which outputs:
```shell
WebPageTest
    ✓ page load time took 2500ms and should be no more than 3000ms

  1 passing (2 ms)
```

## Reporter
WebPageTest API Wrapper Test Specs use [Mocha](http://mochajs.org/) to build and run test suites. The following [reporters](https://mochajs.org/#reporters) are available:
* dot (default)
* spec
* tap
* xunit
* list
* progress
* min
* nyan
* landing
* json
* doc
* markdown
* teamcity

## Test Specs suggestions

### By MIME type
By either sync testing or just fetching results with the `--breakdown` option, it is possible to test by MIME type:

```javascript
{
  "median": {
    "firstView": {
      "breakdown": {
        "js": {
          "requests": 6,
          "bytes": 200000
        },
        "css": {
          "requests": 1,
          "bytes": 50000
        },
        "image": {
          "requests": 10,
          "bytes": 300000
        }
      }
    }
  }
}
```
The spec above only allows up to 6 JS requests summing up to 200KB, 1 CSS request up to 50KB and no more than 10 images up to 300KB total.

### By Processing Breakdown
When sync testing in Chrome with the `--timeline` option, it is possible to test by Processing Breakdown:

```javascript
{
  "run": {
    "firstView": {
      "processing": {
        "RecalculateStyles": 1300,
        "Layout": 2000,
        "Paint": 800
      }
    }
  }
}
```
The spec above only allows up to 1300ms of Recalculate Styles, 2000ms of Layout and 800ms of Paint time processing. Thus, avoiding rendering regression once these metrics are know by measuring multiple times from previous tests.


## Jenkins Integration
Integration with Jenkins and other CI tools is seamless: Using a sync test command with either `--poll` or `--wait` (if Jenkins server is reachable from private instance of WebPageTest server) and specifying `--specs` file or JSON string with either `tap` or `xunit` as `--reporter`.

### Configuration
#### TAP
_\* TAP plugin installed from Jenkins Plugin Manager_
![tap configuration](http://i.imgur.com/7jaQ854.png)

#### JUnit
![junit configuration](http://i.imgur.com/MgFa33m.png)

### Reports
#### TAP
![tap report](http://i.imgur.com/8Dr8Z7Z.png)

#### JUnit
![junit report](http://i.imgur.com/Aktm40H.png)

## Travis-CI Integration
Similarly to [Jenkins Integration](./Test-specs#jenkins-integration), [Travis-CI](https://travis-ci.org/) also requires sync test command via `--poll` option since it's very unlikely Travis-CI workers are reachable from private or public instances of WebPageTest servers. `--specs` obviously is required to test the results but `--reporter` is not so important because Travis-CI relies on the exit status rather than the output format like Jenkins does.

### Configuration
The following is an example of WebPageTest performance test for a contrived Node project in a GitHub public repo. Add a test script into `package.json` file:
```javascript
{
  "name": "example",
  "version": "0.0.1",
  "dependencies": {
    "webpagetest": ""
  },
  "scripts": {
    "test": "./node_modules/webpagetest/bin/webpagetest
             test http://staging.example.com
             --server http://webpagetest.example.com
             --key $WPT_API_KEY
             --first
             --location MYVM:Chrome
             --poll
             --timeout 60
             --specs specs.json
             --reporter spec"
  }
}
```
_\* test script's line-breaks added for code clarity, it should be in a single line_

The test script above will:

1. schedule a test on private instance of WebPageTest hosted on http://webpagetest.example.com which must be publicly reachable from Travis-CI workers
1. use WebPageTest API Key from `WPT_API_KEY` (environment variable, see [Security](./Test-specs#security) below)
1. test http://staging.example.com which must be publicly reachable from WebPageTest agents
1. run test for first view only
1. run from location **MYVM** on **Chrome** browser
1. poll results every 5 seconds (default)
1. timeout in 60 seconds if no results are available
1. test the results against `specs.json` spec file
1. output using the **spec** reporter

### Security
Since tests will be scheduled from public instances of Travis-CI workers WebPageTest API keys (`--key` or `-k`) should be used to prevent abuse, but **do not** put unencrypted API keys in public files. Fortunately Travis-CI provides an easy way to do that via [Secure Environment Variables](http://about.travis-ci.org/docs/user/build-configuration/#Secure-environment-variables) to avoid explicitly passing `$WPT_API_KEY` in the public `.travis.yml` file.

#### Encrypting WebPageTest API Key
Install **travis** and go to the repo directory:
```
gem install travis
cd repo_dir
```
Next, encrypt WebPageTest API Key as a secure environment variable:
```
travis encrypt WPT_API_KEY=super_secret_api_key_here --add
```
Note that it must run from the repo directory or use `-r` or `--repo` to specify the repo name in the format `user/repo`, e.g.: `marcelduran/webpagetest-api`.

By default the `--add` flag above will append the encrypted string into `.travis.yml` file as:
```
env:
  global:
    - secure: <encrypted WPT_API_KEY=super_secret_api_key_here string>
```

### Report
![travis-ci report](http://i.imgur.com/sMLGvQ6.png)

[Live sample report](https://travis-ci.org/marcelduran/travis-playground/builds/9244352)

## Drone.io
Similar but a bit simpler than [Travis-CI Integration](./Test-specs#travis-ci-integration), [Drone.io](https://drone.io/) has a user friendly interface that allows straight-forward and secure configuration.

### Configuration
![drone.io configuration](http://i.imgur.com/yXbkal1.png)

### Report
![drone.io configuration](http://i.imgur.com/ysT7M2a.png)

[Live sample report](https://drone.io/github.com/marcelduran/travis-playground/4)