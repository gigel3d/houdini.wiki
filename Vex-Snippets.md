### Groups

**Set groups on first and last point**
```ruby
if (@ptnum == 0)
    setpointgroup(0, "frontpt", @ptnum, 1, "set");
if (@ptnum == (@numpt-1))
    setpointgroup(0, "backpt", @ptnum, 1, "set");
```

**Set edge group based on direction and tolerance**
```ruby
vector n = normalize(chv("direction"));
float tolerance = ch("tolerance");
string group = chs("group_name");

int pts[] = neighbours(0, @ptnum);
foreach (int pt; pts)
{
    if (@ptnum < pt) {
        vector p = point(0, "P", pt);
        vector dir = normalize(@P - p);
            if (1 - abs(dot (dir,n)) <= tolerance) {
                setedgegroup ( 0, group, @ptnum, pt, 1 );
                s@edgeselect = group;
            }
    }
}
```

### Attributes


**Count number of unique string attributes**
```ruby
int maxVar = nuniqueval(0, "prim", "name");
i@maxVar = maxVar;
```

**Get attribute value**
```ruby
point("../attribwrangle1",0, "sizeX", 0)
```

**Get bound size**
```ruby
vector size = getbbox_size(0);
f@sizeX = size[0];
f@sizeY = size[1];
f@sizeZ = size[2];
```

### Curves


**Bend curve**
```ruby
float ptnum = @ptnum;
float ptmax = @numpt;

@gradient = ptnum/ (ptmax-1);

float scale = chf("scale");
vector dir = chv("dir");
float ramp = chramp("ramp", @gradient);

@P += ramp * dir * scale;
```

**Curve from profile**
```ruby
float profile = chramp("profile", 1);
int pointCount = chi("./profile");

int pnts[];

for(int i=1; i<=pointCount; i++)
{
    float pointPos = ch("./profile" + itoa(i) + "pos");
    float pointVal = ch("./profile" + itoa(i) + "value");
    int newPt = addpoint(0, set(pointPos, pointVal, 0));
    append(pnts, newPt);
}

addprim(0, "polyline", pnts);
```

### Points


**Offset based on normal direction**
```ruby
@P += @N * chf("dist");
```

**Ray to min value**
```ruby
v@P = minpos(1, v@P);
```

### Noises


**Simplex noise**
```ruby
float scale = chf("scale");
float offset = chf("offset");
float amp = chf("amplitude");

vector pos = @P * scale;
vector4 dir = set(pos.x, pos.y, pos.z, offset);

vector noise = xnoise((@P * scale)+ dir) * amp;
noise = fit(noise, 0, amp, -1, 1 );
noise = noise * amp;

@P += @N * noise;
```

**Ripple noise**
```ruby
vector pos = @P * chf("scale");
vector4 v = set(pos.x, pos.y, pos.z, chf("offset"));
float val = noise(v);

val = sin(val * $PI * 2.0 * chi("waveNum"));

@P += @N * val * chf("waveHeight");
```

**Perlin noise**
```ruby
float scale = chf("scale");
float offset = chf("offset");
float amp = chf("amplitude");

vector pos = @P * scale;
vector4 dir = set(pos.x, pos.y, pos.z, offset);

vector noise = noise((@P * scale)+ dir) * amp;
noise = fit(noise, 0, amp, -1, 1 );
noise = noise * amp;

@P += @N * noise;
```