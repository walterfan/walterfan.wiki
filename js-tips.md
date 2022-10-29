# How to 

## How to check if a checkbox is checked

```
<input type="checkbox" id="sharingVideo" name="sharingVideo" value="sharingVideo">
<script>
var hasVideo = document.getElementById('sharingVideo').checked;
console("hasVideo=", hasVideo);
</script>
```

## How to get selected value of a select box

```
<select id="cameras">
<option value="a">a</option>
<option value="b">b</option>

</select>

<script>
var selectedCamera = document.getElementById('cameras').value;
console("selectedCamera=", selectedCamera);
</script>

```