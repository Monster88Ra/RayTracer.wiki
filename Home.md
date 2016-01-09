### Welcome to the RayTracer wiki!

_Here are some references,now it are following:_

* Anti Aliasing [1]

We use super anti aliasing.A simple way to antialias an image is to compute the average color
for the area of the pixel rather than the color at the center point,codes like these(n2 is square):

<pre><code>
for each pixel (i,j) do
	c = 0
	for p = 0 to n − 1 do
     		for q = 0 to n − 1 do
         		c = c + ray-color(i + (p + 0.5)/n, j + (q + 0.5)/n)
cij = c/n2
</pre></code>

This is usually called regular sampling.Note that this produces the same answer as
rendering a traditional ray-traced image with one sample per pixel at nxn by nyn
resolution and then averaging blocks of n by n pixels to get a nx by ny image.One potential problem with taking samples in a regular pattern within a pixel
is that regular artifacts such as moir´e patterns can arise.But it  can be solved by random sample
<pre><code>
for each pixel (i,j) do
	c = 0
		for p = 1 to n2 do
     			c = c+ ray-color(i + ξ, j + ξ)
cij = c/n2
</pre><code>

Here ξ is a call that returns a uniform random number in the range [0,1)
So the codes can be

<pre><code>
for each pixel (i,j) do
	c = 0
	for p = 0 to n − 1 do
		for q = 0 to n − 1 do
			c = c + ray-color(i + (p + ξ)/n, j + (q + ξ)/n)
cij = c/n2
</pre><code>


* Glossy Reflection [2]
* Materials [3]
* Matrix Axis Base [4]
* Bias of Point [5]