# k8sNwRtlSdr.com
RTL-SDR.COM based version of napervilleweather.com, served as **napervilleweather.com**,
**www.napervilleweather.com** and **rtlsdr.napervilleweather.com**.
Originally copied from k8sNw.com. On 2026-12-03 napervilleweather.com and www moved here from
nwcom, and [k8sNw.com](https://github.com/jkozik/k8sNw.com) (the Cumulus-based site) was retired.

- Image: jkozik/nwrtlsdr.com:v1
- Deployment/Service: nwrtlsdr (NodePort, port 80)
- HTTPRoute: nwrtlsdr-route -> napervilleweather.com, www.napervilleweather.com,
  rtlsdr.napervilleweather.com via weather-gateway (envoy-gateway-system)
- PV/PVC: nwrtlsdr-persistent-storage (ReadOnlyMany, mounted readOnly at /var/www/html/mount)
  NFS 192.168.100.153:/home/nfs/weather-stations/weewxrtlsdr/public_html
  (written by the ftp-weewxrtlsdr deployment)

Deploy: `kubectl apply -f .`
