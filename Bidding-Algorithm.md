/**

 *users[seed];(参与每竞拍的总人数;seed表示之前总共竞拍的次数,同下)

 *seats[seed];(每次竞拍的座位数)

 *bid[seed][price];(所有参与竞拍的人每次的出价)

 *fee[seed];(之前每次竞拍时,地面直接升舱的价格,目前简单处理为:商务舱价格-经济舱价格)

 *presentFee;(本次竞拍,地面直接升舱的价格)

 *presentSeat;(本次竞拍的座位数)

 */


function prediction(users, seats, bid, fee, presentFee, presentSeat) 

{

	var result = {};
	var seed = users.length;
	var pp = new Array(seed);
	var sum=0, lowerbound, upperbound, minimum, mid, high, zero;
	for(var i=0; i<seed; i++){
		bid[i].sort();
		lowerbound = bid[i][users[i]-seats[i]];      // 之前每次竞拍中获取到升舱机会的最低价格
		pp[i] = (lowerbound/fee[i])*presentFee; //把之前每次竞拍的原始升舱价格换位本次竞拍中的原始升舱价格价格之后，
						        //得到的可能竞拍到座位所需要花到的最低的价格
		sum += pp[i];     //这些所有可能的最低价格的总和 
	}
	mid = sum/seed;           //取平均值
	sum = 0;

	for(var j=0; j<seed; j++){
		bid[j].sort();
		upperbound = bid[j][users[j]-1];        // 之前每次竞拍中升舱最高价格
		pp[j] = (upperbound/fee[j])*presentFee // 预测的可能的竞拍中的最高价格
		sum += pp[j];
	}
	high = sum/seed;          //取平均值
	sum = 0;
	
	for(var k=0; k<seed; k++){
		bid[k].sort();
		minimum = bid[k][0];        //参与之前每次竞拍中，参与者所出的最低的价格的
		pp[k] = (minimum/fee[k])*presentFee;
		sum += pp[k];
	}
	zero = sum/seed;          //取平均值

	for(var n=0; n<=10; n++){
		if(n<=5){
			var x = 2*(mid-zero)*(n%10) + zero;
			result[x] = n%10;
		}
		else{
			var x = 2*(high-mid)*(n%10) + high - 2*(high/mid);
			result[x] = n%10;
		}
	}
	return result;
};