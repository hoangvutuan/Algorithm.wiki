https://vi.wikipedia.org/wiki/NP-kh%C3%B3
https://vi.wikipedia.org/wiki/NP-%C4%91%E1%BA%A7y_%C4%91%E1%BB%A7
https://vi.wikipedia.org/wiki/NP-kh%C3%B3
---------------
Welcome to the Algorithm wiki!
http://www.giaithuatlaptrinh.com/?p=99
https://nhannguyen95.wordpress.com/2017/page/14/

https://web.stanford.edu/class/cs124/lec/med.pdf

Bài toán Edit distance là bài toán cơ bản cho những người mới bắt đầu học quy hoạch động. Nếu 2 xâu đầu vào đều có độ dài N thì độ phức tạp của thuật toán quy hoạch động là O(N^2). Một câu hỏi cơ bản là chúng ta có thể cải tiến được thuật toán này không?
Kĩ thuật 4 người nga (four-russian techniques) cải tiến thuật toán này một chút với thời gian O(N^2/log^2N) (ví dụ xem tại đây: http://engr.uconn.edu/…/C…/AlgoBioinfo-2007/fourrussians.pdf)
Tuy nhiên, cho đến nay, người ta vẫn chưa "thực sự" tìm ra lời giải tốt hơn O(N^2). "Thực sự" có thể hiểu là thuật toán O(N^(2 - epsilon)) với một hằng số epsilon bất kì. Paper gần đây của Arturs Backurs và Piotr Indy(http://arxiv.org/abs/1412.0348) chứng minh rằng sẽ "rất khó" để có được thuật toán như vậy.
Xem thêm tại: http://blogs.mathworks.com/…/40-year-old-algorithm-that-c…/…