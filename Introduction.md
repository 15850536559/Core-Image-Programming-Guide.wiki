**About Core Image 关于核心图像**  
Core Image is an image processing and analysis technology designed to provide near real-time processing for still and video images. It operates on image data types from the Core Graphics, Core Video, and Image I/O frameworks, using either a GPU or CPU rendering path. Core Image hides the details of low-level graphics processing by providing an easy-to-use application programming interface (API). You don’t need to know the details of OpenGL or OpenGL ES to leverage the power of the GPU, nor do you need to know anything about Grand Central Dispatch (GCD) to get the benefit of multicore processing. Core Image handles the details for you.  
  
核心图像是一种图像处理和分析技术，旨在为静止和动态图像提供接近实时的处理。它运行在从核心显卡，核心视频和图像I / O框架获得的图像数据类型上，使用一个GPU或CPU渲染路径。核心图像通过提供一个易于使用的应用程序编程接口（API）隐藏了低级别的图形处理的细节。你不需要知道OpenGL或者OpenGL ES的细节以充分利用GPU的能力，也不需要了解任何大中央调度（GCD）的事情来得到的多核心处理的好处。核心图像为你处理这些细节。

图 I-1  核心图像与操作系统的关系
![](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Conceptual/CoreImaging/art/architecture_2x.png)  

**At a Glance 初看之下**  
The Core Image framework provides:

* Access to built-in image processing filters  
* Feature detection capability  
* Support for automatic image enhancement  
* The ability to chain multiple filters together to create custom effects  
* Support for creating custom filters that run on a GPU  
* Feedback-based image processing capabilities  
On OS X, Core Image also provides a means for packaging custom filters for use by other apps.  

核心图像的框架提供：  
* 内置图像处理滤镜的接口  
* 特征检测能力  
* 自动图像增强支持  
* 链接多个滤镜共同打造自定义效果的能力  
* 支持创建自定义滤镜在GPU上运行  
* 基于反馈的图像处理能力  
在OS X中，核心图像还提供了定制包装的滤镜在其他应用中使用的一种手段。  

**Core Image is Efficient and Easy to Use for Processing and Analyzing Images**  
Core Image provides more than 90 built-in filters on iOS and over 120 on OS X. You set up filters by supplying key-value pairs for a filter’s input parameters. The output of one filter can be the input of another, making it possible to chain numerous filters together to create amazing effects. If you create a compound effect that you want to use again, you can subclass CIFilter to capture the effect “recipe.”  

There are more than a dozen categories of filters. Some are designed to achieve artistic results, such as the stylize and halftone filter categories. Others are optimal for fixing image problems, such as color adjustment and sharpen filters.  

Core Image can analyze the quality of an image and provide a set of filters with optimal settings for adjusting such things as hue, contrast, and tone color, and for correcting for flash artifacts such as red eye. It does all this with one method call on your part.  

Core Image can detect human face features in still images and track them over time in video images. Knowing where faces are can help you determine where to place a vignette or apply other special filters.  

**核心图像用于分析和处理图像简单高效**  
核心影像提供了iOS上的90多个内置的滤镜和在OS X上的120多个。你可以通过一个滤镜的输入参数提供键-值对来设置滤镜。一个滤镜的输出可以是另一个的输入，从而有可能连接众多滤镜，共同创造惊人的效果。如果创建了多次使用的复合效果，你可以继承CIFilter拍摄效果的“诀窍”。  
滤镜有十几大类，一些被设计以实现艺术效果，如风格化和半色调滤镜的类别；其它的适合于定影图像的问题，如色彩调节和锐化滤镜。  
核心图片可以分析图像的质量，并提供一组具有用于调节诸如色调，对比度和色调最佳设置的滤镜，并用于校正闪光工件诸如红眼。你只要一次方法调用它就会实现这里的所有功能。  
核心图像可以识别人脸特征的静止图像，并在视频图像上一直跟踪。知道哪里有人脸可以帮助您确定在何处放置一个简述或应用其他特殊的滤镜。  
相关链接：[Processing Images](Processing Images), [Detecting Faces in an Image](Detecting Faces in an Image), [Auto Enhancing Images](Auto Enhancing Images), [Subclassing CIFilter:Recipes for Custom Effects](Subclassing CIFilter Recipes for Custom Effects)  

**Query Core Image to Get a List of Filters and Their Attributes**  
Core Image has “built-in” reference documentation for its filters. You can query the system to find out which filters are available. Then, for each filter, you can retrieve a dictionary that contains its attributes, such as its input parameters, defaults parameter values, minimum and maximum values, display name, and more.  

**查询核心图像得到一列滤镜和它们的属性**  
核心图像有其滤镜的内置参考文档，你可以查询系统以找出可用的滤镜。然后对于每个滤镜，则可以检索字典，包含它的属性例如其输入参数，默认参数值，最小值和最大值，显示名称等等。  
相关链接：[Querying the System for Filters](Querying the System for Filters)  

**Core Image Can Achieve Real-Time Video Performance**  
If your app needs to process video in real-time, there are several things you can do to optimize performance.  

**核心图像可以达到实时视频的效果**  
如果你的应用需要实时处理视频，你可以做许多东西来优化其表现。  
相关链接：[Getting the Best Performance](Getting the Best Performance)  

**Use an Image Accumulator to Support Feedback-Based Processing**  
The CIImageAccumulator class is designed for efficient feedback-based image processing, which you might find useful if your app needs to image dynamical systems.  

**使用图像收集器来支持基于反馈的处理**  
 CIImageAccumulator类是专为高效的基于反馈的图像处理设计的，如果你的应用程序需要生成动态图象系统，你可能会发现它有用。  
相关链接：[Using Feedback to Process Images](Using Feedback to Process Images)  

**Create and Distribute Custom Kernels and Filters**  
If none of the built-in filters suits your needs, even when chained together, consider creating a custom filter. You’ll need to understand kernels—programs that operate at the pixel level—because they are at the heart of every filter.  
In OS X, you can package one or more custom filter as an image unit so that other apps can load and use them.  

**创建并分配自定义内核与滤镜**  
如果没有内置滤镜适合你的需求，即使在串联在一起也没有，那么考虑创建一个自定义过滤器。你要明白，内核程序工作在像素级，因为他们在每个滤镜的心脏部位。  
在OS X中，你可以打包一个或多个自定义过滤器的图像单元，这样其他应用可以加载并使用它们。  
相关链接：[What You Need to Know Before Writing a Custom Filter](What You Need to Know Before Writing a Custom Filter),[Creating Custom Filters](Creating Custom Filters),[Packaging and Loading Image Units](Packaging and Loading Image Units)