# 666
windows homework
// 下载任务类
public class DownloadTask
{
    public string Url { get; set; }
    public string SavePath { get; set; }
    public long TotalBytes { get; set; }
    public long DownloadedBytes { get; set; }
    public string Status { get; set; } // Pending, Downloading, Paused, Completed, Cancelled
    public double Speed { get; set; } // KB/s
    public CancellationTokenSource Cts { get; set; }
}

// 下载管理器 - 并发控制核心
public class DownloadManager
{
    private readonly SemaphoreSlim _semaphore = new SemaphoreSlim(3); // 最大并发数
    private readonly List<DownloadTask> _tasks = new List<DownloadTask>();
    private readonly HttpClient _httpClient = new HttpClient();
    
    public async Task StartDownloadAsync(DownloadTask task)
    {
        await _semaphore.WaitAsync();
        try
        {
            task.Status = "Downloading";
            task.Cts = new CancellationTokenSource();
            
            var response = await _httpClient.GetAsync(task.Url, 
                HttpCompletionOption.ResponseHeadersRead, task.Cts.Token);
            response.EnsureSuccessStatusCode();
            
            task.TotalBytes = response.Content.Headers.ContentLength ?? -1;
            
            using var stream = await response.Content.ReadAsStreamAsync();
            using var fileStream = new FileStream(task.SavePath, FileMode.Create, 
                FileAccess.Write, FileShare.None);
            
            var buffer = new byte[8192];
            long totalRead = 0;
            var sw = Stopwatch.StartNew();
            
            while (true)
            {
                var read = await stream.ReadAsync(buffer, 0, buffer.Length, task.Cts.Token);
                if (read == 0) break;
                
                await fileStream.WriteAsync(buffer, 0, read);
                totalRead += read;
                task.DownloadedBytes = totalRead;
                
                // 每秒更新速度
                if (sw.ElapsedMilliseconds >= 1000)
                {
                    task.Speed = (totalRead / 1024.0) / sw.Elapsed.TotalSeconds;
                }
            }
            task.Status = "Completed";
        }
        catch (OperationCanceledException)
        {
            task.Status = "Cancelled";
        }
        finally
        {
            _semaphore.Release();
        }
    }
}
