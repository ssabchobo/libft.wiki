```
  1 /* ************************************************************************** */          
  2 /*                                                                            */
  3 /*                                                        :::      ::::::::   */
  4 /*   ft_memmove.c                                       :+:      :+:    :+:   */
  5 /*                                                    +:+ +:+         +:+     */
  6 /*   By: chanhlee <chanhlee@student.42seoul.>       +#+  +:+       +#+        */
  7 /*                                                +#+#+#+#+#+   +#+           */
  8 /*   Created: 2021/01/14 17:06:43 by chanhlee          #+#    #+#             */
  9 /*   Updated: 2021/01/16 13:54:14 by chanhlee         ###   ########.fr       */
 10 /*                                                                            */
 11 /* ************************************************************************** */
 12 
 13 void    *ft_memmove(void *dest, const void *src, size_t len)
 14 {
 15     unsigned char   *dest_ptr; //복사할 것을 버퍼에 두기 위한 변수
 16     unsigned char   *src_ptr; //복사할 것을 버퍼에 두기 위한 변수
 17     size_t          i;
 18 
 19     dest_ptr = (unsigned char*)dest; //선언해준 변수에 매개변수를 통해 읽어온 주소를 넣어줌 
 20     src_ptr = (unsigned char*)src; //선언해준 변수에 매개변수를 통해 읽어온 주소를 넣어줌 
 21     if (dest <= src) // src의 주소가 dest보다 큰 값일때 (memmove함수는 첫번째 바이트부터 복사)
 22     {
 23         i = 0;
 24         while (i < n)
 25         {
 26             dest_ptr[len] = src_ptr[len];
 27             i++;
 28         }
 29     }
 30     else // src의 주소가 dest보다 작은 값일때 (memmove함수는 마지막 바이트부터 복사)
 31     {
 32         i = n - 1;
 33         while (i >= 0)
 34         {
 35             dest_ptr[i] = src_ptr[i];   
 36             i--;
 37         }
 38     }
 39     return (dest); //반환값은 dest의 주소
 40 }
```
