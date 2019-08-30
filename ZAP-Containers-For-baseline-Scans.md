### Docker Run Command:
docker run -v $(pwd):/zap/wrk/:rw -t owasp/zap2docker-stable zap-full-scan.py -c ./full-scan.conf -n./Text.context -t http://mywebsite.com/ -r test-report.html

### References:
* https://github.com/zaproxy/zaproxy/wiki/Docker
* https://github.com/zaproxy/zaproxy/wiki/ZAP-Baseline-Scan
* https://github.com/zaproxy/zaproxy/wiki/ZAP-API-Scan
* https://github.com/zaproxy/zaproxy/wiki/ZAP-Full-Scan
* https://github.com/zaproxy/zaproxy/wiki/Packaged-Scans