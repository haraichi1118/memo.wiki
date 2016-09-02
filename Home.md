下記のjavaで書かれたソースを元に解答せよ。

public class Main {
    public static void main(String[] args) throws Exception {
        
        int[] numbers = {13,24,35,64,75,869,997,1008,2239,11244};
        
        int sum = 0;
        for (int num : numbers) {
            if (num % 2 == 0) {
                sum = sum + num;
            }
        }
        System.out.println(" sum=" + sum);
    }
}

https://paiza.io/projects/9bc4YwD905n_0Ii-wTzCIg


①下記のソースを元に□に当てはまる部分をscalaで書き直なさい。(文字数制限30字以内)

object Main extends App{
    val n = Seq(13,24,35,64,75,869,997,1008,2239,11244)
    □
}

②下記のソースを元に□に当てはまる部分を解凍せよ。
　奇数だけを出力する処理をscalaで書きなさい。(文字数制限40字以内)

object Main extends App{
    val n = Seq(13,24,35,64,75,869,997,1008,2239,11244)
    □
}


https://paiza.io/projects/o9zp9hLE-lSGYucySzDYKA