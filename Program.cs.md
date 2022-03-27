```cs
// See https://aka.ms/new-console-template for more information
using System.Text;
using Newtonsoft.Json.Linq;

Console.WriteLine("Hello, World!");

var src = new DirectoryInfo("./TextAsset");
var dest = Directory.CreateDirectory($".\\dest\\{src.FullName.Split("\\").Last()}");

using var o = File.Create("urls3.csv");
using var writer = new StreamWriter(o);
writer.WriteLine("a");

foreach (var f in src.EnumerateFiles("*.*", SearchOption.AllDirectories))
{
  var path = f.FullName.Replace($"{src.FullName}\\", String.Empty);
  var destPath = Path.Combine(dest.FullName, path);

  Console.WriteLine("◆");
  Console.WriteLine(path);

  using var file = f.OpenText();
  var Jsondata = JArray.Parse(file.ReadToEnd() ?? "");
  var sceneName = "";
  var standIdSet = new HashSet<string>(); 
  var unitIdSet = new HashSet<string>();
  foreach (JObject element in Jsondata)
  {
    var r = element.TryGetValue("$type", out var token);
    if (!r) continue;
    var type = token.ToString();

    r = element.TryGetValue("standImagePath", out var standImagePath);
    if (r && !String.IsNullOrEmpty($"{standImagePath}")) writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/{standImagePath}_stand.png.ab");
    if (r && !String.IsNullOrEmpty($"{standImagePath}")) writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/{standImagePath}_adv.png.ab");

    r = element.TryGetValue("imageId", out var imageId);
    if (r && !String.IsNullOrEmpty($"{imageId}") && $"{imageId}".Length != 1 && $"{imageId}" != "-1")
    {
      if (standIdSet.Contains($"{imageId}")) continue;
      standIdSet.Add($"{imageId}");
      Console.WriteLine($"{imageId}");
      if ($"{imageId}".StartsWith("Extra"))
      {
        // writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/Extra/extra_10001007/extra_10001007_adv.png.ab");
        writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/{imageId}_adv.png.ab");
        writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/{imageId}_stand.png.ab");
      }else{
      writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/unit/{imageId.ToString().Substring(0,10)}/{imageId}_adv.png.ab");
      writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/unit/{imageId.ToString().Substring(0,10)}/{imageId}_stand.png.ab");
      }
    }

    // r = element.TryGetValue("bgmName", out var bgmName);
    // if (r && !String.IsNullOrEmpty($"{bgmName}")) writer.WriteLine($"https://cdn-production.geminionline.net/public/assets/WebGL/bgm/{bgmName}.ab");

    // r = element.TryGetValue("bgName", out var bgName);
    // if (r && !String.IsNullOrEmpty($"{bgName}"))
    // {
    //   writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/unitr18/{bgName}.ab");
    //   writer.WriteLine($"https://cdn-production.geminionline.net/public/e_assets/default_assets/WebGL/image/bg/{bgName}.ab");
    // }

    // r = element.TryGetValue("voice", out var voice);
    // if (r && !String.IsNullOrEmpty($"{voice}")) writer.WriteLine($"https://cdn-production.geminionline.net/public/sound_assets/Raw/charactervoice/{voice}");
  }

}

writer.Close();
```