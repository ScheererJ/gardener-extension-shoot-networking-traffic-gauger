<p>Packages:</p>
<ul>
<li>
<a href="#shoot-networking-traffic-gauger.extensions.config.gardener.cloud%2fv1alpha1">shoot-networking-traffic-gauger.extensions.config.gardener.cloud/v1alpha1</a>
</li>
</ul>

<h2 id="shoot-networking-traffic-gauger.extensions.config.gardener.cloud/v1alpha1">shoot-networking-traffic-gauger.extensions.config.gardener.cloud/v1alpha1</h2>
<p>

</p>

<h3 id="configuration">Configuration
</h3>


<p>
Configuration contains information about the network traffic gauger configuration.
</p>

<table>
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>

<tr>
<td>
<code>networkTrafficGauger</code></br>
<em>
<a href="#networktrafficgauger">NetworkTrafficGauger</a>
</em>
</td>
<td>
<em>(Optional)</em>
<p>NetworkTrafficGauger contains the configuration for the network traffic gauger</p>
</td>
</tr>
<tr>
<td>
<code>healthCheckConfig</code></br>
<em>
<a href="#healthcheckconfig">HealthCheckConfig</a>
</em>
</td>
<td>
<em>(Optional)</em>
<p>HealthCheckConfig is the config for the health check controller.</p>
</td>
</tr>

</tbody>
</table>


<h3 id="networktrafficgauger">NetworkTrafficGauger
</h3>


<p>
(<em>Appears on:</em><a href="#configuration">Configuration</a>)
</p>

<p>
NetworkTrafficGauger contains the configuration for the network traffic gauger.
</p>


